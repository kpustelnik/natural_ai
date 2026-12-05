# Metro AGH

Projekt z przedmiotu Algorytmy inteligentne inspirowane naturą (AGH, WEAIiIB).

Pomysł: gdyby przez kampus AGH puścić linię metra, przy których budynkach powinny być stacje i w jakiej kolejności? Liczy to algorytm mrówkowy (MAX-MIN Ant System). Popyt bierzemy z planów zajęć w USOS, a czasy dojść z grafu chodników z OpenStreetMap połączonego z budynkami i szybami metra. Linia jest tym lepsza, im mniej czasu studenci łącznie spędzają na przejściach między zajęciami w ciągu tygodnia.

Do tego jest model 3D kampusu w przeglądarce (three.js) z pociągami i ok. 20 500 studentami, w wariancie bez metra i z metrem: **https://kpustelnik.github.io/natural_ai/**

Najlepsza linia z 5 stacjami skraca łączny czas przejść o 11,6 %, z 10 stacjami o 15,1 %. Wykresy i tabele są w `docs/figures/`.

## Pipeline

```
USOS ──► usos/timetable.csv, groups.csv, cohorts.csv, rooms.csv
GTFS ──► transit/stops.csv, rides.csv
            │
            ▼
populacja studentów ──► demand/legs.parquet, od.parquet
                                     │
OSM + data/campus/*.yaml ──► network/nodes.parquet, edges.parquet
                                     │
                                     ▼
                           instance/instance.npz
                                     │
                                     ▼
                     ACO ──► best_line.json, trace.npz
                                     │
                                     ▼
                     symulacja tygodnia (bez metra / z metrem)
                                     │
                                     ▼
                     web/public/data/ ──► web/ (React + three.js)
```

Każdy etap to osobny skrypt w `scripts/`, który czyta pliki zapisane przez poprzedni. Formaty tych plików są opisane w [docs/data_contracts.md](docs/data_contracts.md).

## Katalogi

- `src/metro_agh/` – kod: `usos/`, `transit/`, `campus/` (OSM), `demand/`, `network/`, `aco/`, `baselines/`, `walk/`, `simulation/`, `geometry/`, `web/` (eksport dla przeglądarki)
- `scripts/` – pipeline (`01_…` do `06_…`), eksperymenty i wykresy
- `data/campus/` – ręcznie opisane budynki (YAML) i poprawki do OSM
- `data/processed/` – wyniki kolejnych etapów (w repo)
- `data/sample/` – mały syntetyczny kampus do testów
- `experiments/configs/` – konfiguracje eksperymentów, `experiments/results/` – przebiegi
- `docs/figures/` – wykresy i tabele do sprawozdania
- `web/` – wizualizacja (React, three.js, TypeScript, Vite)
- `tests/` – testy (pytest)

## Instalacja

Używamy [uv](https://docs.astral.sh/uv/), który sam pobiera właściwego Pythona i instaluje zależności z `uv.lock`.

```bash
uv sync
uv run pre-commit install
```

Nową zależność dodaje się przez `uv add <pakiet>` i commituje razem z `uv.lock` (CI robi `uv sync --locked`).

Wizualizacja potrzebuje Node.js: `cd web && npm install`.

## Uruchomienie

Wyniki etapów i przebiegi są w repo, więc żeby obejrzeć wizualizację, nie trzeba niczego pobierać ani liczyć od nowa. Cały pipeline po kolei (parametry w `config.yaml`):

```bash
uv run scripts/01_fetch_usos.py          # plan zajęć z USOS
uv run scripts/01_fetch_transit.py       # przystanki i przejazdy z GTFS
uv run scripts/02_build_campus.py        # OSM -> campus.gpkg, graf pieszy
uv run scripts/03_build_demand.py        # studenci i ich przejścia
uv run scripts/04_optimize.py            # ACO -> best_line.json
uv run scripts/05_simulate.py            # tydzień bez metra i z metrem
uv run scripts/06_export_web.py --campus # dane dla przeglądarki
```

`01_fetch_usos.py` korzysta tylko z publicznych źródeł (anonimowe metody USOS API i katalog USOSweb), bez logowania i bez nazwisk prowadzących. Pierwszy pełny crawl trwa ok. godziny, potem wszystko jest w cache `data/raw/usos/`, a `--offline` przebudowuje CSV bez sieci. Plany sal pokazują bieżący tydzień, więc crawl trzeba puszczać w tygodniu zajęć.

Dodatkowe flagi `02_build_campus.py`: `--bootstrap` tworzy szkielety YAML nowych budynków (istniejących nie nadpisuje), `--refresh` pobiera OSM jeszcze raz.

Eksport replayów (po `--campus`):

```bash
uv run scripts/06_export_web.py --aco      # przebiegi ACO z trace.npz
uv run scripts/06_export_web.py --metro    # najlepsza linia z pociągami
uv run scripts/06_export_web.py --sim      # studenci, oba scenariusze, statystyki
uv run scripts/05_simulate.py --showcase   # dodatkowe linie z showcase.yaml
uv run scripts/06_export_web.py --showcase
uv run scripts/walk_aco.py                 # ruch pieszy w szczycie z tłokiem
uv run scripts/06_export_web.py --walk
uv run scripts/06_export_web.py --fake     # dane syntetyczne
```

`--watch` przebudowuje eksport po każdym zapisie YAML, `--aerial` pobiera ortofotomapę GUGiK jako podkład, `--sample` używa kampusu testowego.

Przeglądarka:

```bash
cd web
npm run dev          # serwer deweloperski
npm run model        # Vite + watcher, zmiany w YAML widać od razu
npm test
npm run gen:types    # typy TS z schemas/web po zmianie kontraktów
```

Eksperymenty (plik eksperymentu nadpisuje wybrane klucze z `config.yaml`, wyniki idą do `docs/figures/`):

```bash
uv run scripts/run_experiments.py --config experiments/configs/compare_algorithms.yaml
uv run scripts/plot_experiments.py compare_algorithms
uv run scripts/run_experiments.py --config experiments/configs/k_sweep.yaml
uv run scripts/plot_experiments.py k_sweep
uv run scripts/run_experiments.py --config experiments/configs/aco_ablation.yaml
uv run scripts/plot_extra.py all
uv run scripts/validate_optimum.py
uv run scripts/report_metrics.py
```

Testy i lint:

```bash
uv run pytest
uv run ruff check . --fix
uv run ruff format .
```

## Model

**Graf.** Chodniki z OSM połączone z wnętrzami budynków z `data/campus/buildings/*.yaml` i przejściami z `campus.yaml`. Na kampusie wszystkie budynki są na razie tylko bryłami (LOD1); piętra, korytarze i sale (LOD2/3) są opisane tylko w `data/sample/campus`. Kandydat na stację to szyb przy głównym wejściu budynku (`metro_shaft: true`), razem 55 kandydatów.

**Czas przejazdu metrem:**

```
t = dojście do szybu + zejście + czekanie (headway / 2)
  + tunel / prędkość + postoje na stacjach pośrednich
  + wyjście + dojście do celu
```

Student jedzie metrem tylko wtedy, gdy wychodzi szybciej niż pieszo. Funkcja celu to suma czasów wszystkich przejść w tygodniu.

**ACO.** Mrówka buduje linię z k stacji, wybierając następną z prawdopodobieństwem ∝ τ^α · η^β, gdzie η to popyt w pobliżu kandydata podzielony przez długość tunelu. W MMAS feromon odkłada tylko najlepsza mrówka, a τ jest ograniczone do [τ_min, τ_max].

Algorytm wybiera się kluczem `optimize.algorithm`:

- `mmas`, `acs` – dwa warianty ACO,
- `random` – losowe linie przy tym samym budżecie,
- `greedy` – zachłanne dokładanie stacji,
- `brute_force` – przegląd zupełny (tylko małe instancje).

`optimize.local_search` (domyślnie włączone) poprawia najlepszą linię iteracji zamianami i przestawieniami stacji. Bez niego mrówki też są lepsze od losowych linii, ale optimum trafiają rzadko. `optimize.max_evaluations` daje wszystkim algorytmom ten sam budżet ocenionych linii.

## Walidacja

- ACO kontra przegląd zupełny na podinstancjach (12 kandydatów, k = 4) – `validate_optimum.py`
- MMAS, ACS, losowe i zachłanne, 30 seedów, równy budżet, z local search i bez – `compare_algorithms*.yaml`
- wrażliwość na parametry ACO i liczbę stacji – `aco_ablation.yaml`, `k_sweep.yaml`
- granice: bez metra i „teleportacja” – `validate_optimum.py`
- metryki symulowanego tygodnia (zaoszczędzone minuty, spóźnienia) – `report_metrics.py`

Pomiarów terenowych nie zrobiliśmy, więc czasy dojść z grafu nie są sprawdzone w terenie. Skrypt `validate_field.py` jest gotowy na wypadek, gdyby pomiary powstały (`data/validation/field_measurements.csv`).

## Wizualizacja

Aplikacja w `web/` odtwarza gotowe dane z `web/public/data/`, wszystkie obliczenia robi Python. Są zakładki Campus, Building, Network, Metro i Simulation, menu z replayami (przebiegi ACO, symulacje), widok bez metra / z metrem / obok siebie i panel ze statystykami.

Najważniejsze skróty:

- `/` wyszukiwanie (też sal, np. `D-17/1.38`), `F` pokaż zaznaczenie, `Esc` odznacz
- `1` / `2` / `3` kamera 3D / plan / spacer (WASD)
- spacja start / pauza, `←` / `→` ±15 min
- `PageUp` / `PageDown` piętro budynku
- `M` pomiar, `R` trasa między dwoma punktami
- `X` przezroczysty grunt (widać metro), `S` zrzut ekranu, `?` lista skrótów

Stan widoku jest zapisany w adresie URL.

Strona na GitHub Pages budowana jest przez `.github/workflows/pages.yml` przy każdym pushu na `main`.

## Dane i licencje

- Mapa i budynki: © współtwórcy OpenStreetMap, licencja ODbL.
- Plany zajęć z USOS AGH, używane tylko w celach dydaktycznych. W repo nie ma danych osobowych, tylko popyt zagregowany do grup.
- Rozkłady: GTFS ZTP Kraków. Ortofotomapa: GUGiK (WMS).
