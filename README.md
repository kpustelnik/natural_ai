# Metro AGH

Projekt semestralny z przedmiotu Algorytmy inteligentne inspirowane naturą (AGH, WEAIiIB).

Szukamy linii metra przez kampus AGH: które k budynków dostaje stację i w jakiej kolejności, tak żeby studenci w tygodniu zajęć łącznie jak najkrócej przechodzili między budynkami. Linię projektuje algorytm mrówkowy (MAX-MIN Ant System). Funkcja celu liczy czasy dojść na grafie złożonym z chodników z OpenStreetMap, budynków (wejścia, a wnętrza tam, gdzie są opisane w YAML) i szybów metra. Popyt pochodzi z planów zajęć w USOS.

Wynikiem jest interaktywny model 3D kampusu (three.js): bryły budynków, metro z kursującymi pociągami i ruch ok. 20 500 studentów, którzy mają zajęcia w modelowanym tygodniu, w wariancie bez metra i z metrem. Wizualizacja działa online: **https://kpustelnik.github.io/natural_ai/**.

Najlepsza linia z 5 stacjami skraca łączny czas przejść o 11,6 %, a z 10 stacjami o 15,1 %. Szczegóły wyników są w [docs/aco.md](docs/aco.md).

## Spis treści

- [Pipeline](#pipeline)
- [Struktura katalogów](#struktura-katalogów)
- [Instalacja](#instalacja)
- [Uruchomienie](#uruchomienie)
- [Formaty danych](#formaty-danych)
- [Model](#model)
- [Walidacja](#walidacja)
- [Wizualizacja](#wizualizacja)
- [Strona projektu](#strona-projektu-github-pages)
- [Zasady pracy w repo](#zasady-pracy-w-repo)
- [Podział pracy](#podział-pracy)

## Pipeline

```
USOS ──► data/raw/usos ──► usos/timetable.csv, groups.csv, cohorts.csv, rooms.csv
GTFS ──► data/raw/gtfs ──► transit/stops.csv, rides.csv ──► przystanki w campus.yaml
                                    │
                                    ▼
     populacja (kohorty i liczebności grup z USOS) ──► demand/legs.parquet, od.parquet,
                                                       migrations.csv
                                                            │
OSM ─────────────┐                                          │
data/campus/     ├──► network/nodes.parquet, edges.parquet ─┤
(budynki YAML)  ─┘    (chodniki + wnętrza + szyby metra)    ▼
                                                  instance/instance.npz
                                                            │
                                                            ▼
                                     ACO (MMAS) ──► best_line.json, trace.npz
                                                            │
                                                            ▼
                                   symulacja: bez metra vs z metrem (każdy student)
                                                            │
                                                            ▼
                         web/public/data/ ──► web/ (React + three.js)
```

Każdy etap to osobny skrypt w `scripts/`, który czyta pliki zapisane przez poprzedni. Dzięki temu dało się pracować równolegle na danych testowych z `data/sample/`, zanim przyszły prawdziwe dane z USOS. Formaty plików między etapami opisuje [docs/data_contracts.md](docs/data_contracts.md).

## Struktura katalogów

Dokładną mapę kodu (który plik i która funkcja za co odpowiada) ma [ARCHITECTURE.md](ARCHITECTURE.md).

```
metro-agh/
├── README.md
├── ARCHITECTURE.md             # mapa kodu: pliki i główne funkcje
├── MAIN_IDEA.md                # pomysł projektu na przykładzie, bez kodu
├── pyproject.toml              # zależności, konfiguracja ruff i pytest
├── uv.lock                     # zamrożone wersje zależności (generuje `uv lock`)
├── .python-version             # wersja Pythona dla uv
├── config.yaml                 # wszystkie parametry (ACO, model czasu, obszar kampusu)
├── .gitattributes              # LF wszędzie
├── .editorconfig               # wcięcia, kodowanie, końce linii
├── .pre-commit-config.yaml     # ruff, nbstripout, ochrona przed dużymi plikami i kluczami
├── .github/
│   ├── workflows/ci.yml        # ruff + pytest oraz typy, testy i build web/ (PR i push na main)
│   ├── workflows/pages.yml     # GitHub Pages: wizualizacja 3D
│   └── pull_request_template.md
├── .vscode/                    # rekomendowane rozszerzenia i ustawienia
│
├── schemas/                    # [generowane, w repo] JSON Schema: podpowiedzi w YAML, typy TS
│
├── data/
│   ├── raw/                    # [gitignore] surowe dane, nie edytujemy ręcznie
│   │   ├── usos/               #   cache odpowiedzi USOS API i stron USOSweb
│   │   ├── gtfs/               #   GTFS ZTP Kraków (autobusy, tramwaje)
│   │   └── osm/                #   features.osm, walk.osm (surowe odpowiedzi Overpass)
│   ├── campus/                 # [w repo] ręcznie modelowany kampus
│   │   ├── buildings/*.yaml    #   budynek: piętra, korytarze, sale, schody, wejścia
│   │   ├── campus.yaml         #   przejścia między budynkami, poprawki OSM, przystanki
│   │   ├── osm_building_map.csv #  poprawki klasyfikacji budynków z OSM
│   │   └── usos_room_map.csv   #   poprawki mapowania sal z USOS
│   ├── processed/              # [w repo, poza fake/ i showcase/] wyniki etapów pipeline'u
│   │   ├── osm/                #   campus.gpkg (QGIS), report.md, preview.html
│   │   ├── usos/               #   timetable.csv, groups.csv, cohorts.csv, group_cohorts.csv, rooms.csv
│   │   ├── transit/            #   stops.csv, rides.csv, trips.parquet (GTFS)
│   │   ├── population/         #   students.parquet, enrollments.parquet
│   │   ├── demand/             #   legs.parquet, od.parquet, migrations.csv
│   │   ├── network/            #   nodes.parquet, edges.parquet
│   │   ├── instance/           #   instance.npz (wejście ACO)
│   │   ├── simulation/         #   przejścia studentów i rozkład metra
│   │   └── students_x2/        #   ten sam kampus z dwa razy większą liczbą studentów
│   ├── sample/                 # [w repo] mały syntetyczny zestaw do testów i developmentu
│   └── validation/             # [w repo] szablon pomiarów terenowych
│
├── src/metro_agh/              # kod biblioteczny (importowany przez skrypty)
│   ├── config.py               # wczytanie config.yaml, provenance plików
│   ├── schemas/                # kontrakty danych (pydantic + tabele), patrz docs/data_contracts.md
│   ├── usos/                   # publiczne USOS API + katalog USOSweb, bez logowania
│   │   ├── http.py             # zapytania z cache na dysku i limitem tempa
│   │   ├── pages.py            # parsery stron: plan sali, grupy zajęć, przedmiot
│   │   ├── fetch.py            # crawl: sale -> przedmioty -> grupy (liczba osób, limity)
│   │   ├── full.py             # tabele usos/all/ (cały semestr, wszystkie wydziały)
│   │   └── parse.py            # sala -> budynek, parzystość, liczebności, kohorty -> CSV
│   ├── transit/
│   │   └── gtfs.py             # przystanki kampusu, kursy w szczycie, przejazdy między nimi
│   ├── campus/
│   │   ├── osm.py              # pobranie danych z Overpass (z cache i serwerami zapasowymi)
│   │   ├── osm_process.py      # warstwy: budynki, wejścia, przystanki, bariery, graf pieszy
│   │   ├── osm_report.py       # report.md, issues.json i preview.html
│   │   ├── geo.py              # układy współrzędnych: lon/lat, EPSG:2180, lokalny, web
│   │   └── bootstrap.py        # szkielety LOD1 budynków z OSM (nie nadpisuje istniejących)
│   ├── demand/
│   │   ├── dorms.py            # miejsca w akademikach (YAML albo z powierzchni)
│   │   ├── population.py       # syntetyczni studenci i ich grupy
│   │   └── legs.py             # plan studenta -> przejścia A -> B, OD, migracje
│   ├── network/
│   │   ├── indoor.py           # graf jednego budynku: korytarze, sale, schody, wejścia, szyb
│   │   ├── graph.py            # graf: chodniki + wnętrza + przejścia + przystanki + szyby metra
│   │   └── instance.py         # budowa instance.npz dla ACO
│   ├── aco/
│   │   ├── objective.py        # funkcja celu: ważony łączny czas przejść
│   │   ├── mmas.py             # MAX-MIN Ant System
│   │   ├── acs.py              # Ant Colony System
│   │   ├── local_search.py     # dopracowanie linii: zamiana / przestawienie stacji
│   │   └── common.py           # wynik przebiegu, heurystyka, zapis trace (wspólne)
│   ├── baselines/
│   │   ├── random_search.py    # losowe linie, ten sam budżet co mrówki
│   │   ├── greedy.py           # zachłanne dokładanie stacji
│   │   └── brute_force.py      # optimum dokładne na małych instancjach
│   ├── walk/assign.py          # ACO poziom 1: ruch pieszy w szczycie z tłokiem na chodnikach
│   ├── optimize.py             # wybór algorytmu: optimize.algorithm
│   ├── experiments.py          # serie uruchomień: przeglądy parametrów, ablacje, runs.csv
│   ├── stats.py                # testy statystyczne: Mann–Whitney, Holm, A12
│   ├── validation.py           # pomiary terenowe vs graf (MAE)
│   ├── figures.py              # wspólny styl wykresów do sprawozdania
│   ├── simulation/
│   │   ├── schedule.py         # rozkład jazdy pociągów
│   │   ├── simulate.py         # przejścia każdego studenta, wybór metro / pieszo wg rozkładu
│   │   └── metrics.py          # metryki tygodnia: czas, spóźnione przejścia i zajęcia, udział metra
│   ├── geometry/
│   │   ├── mesh.py             # obrysy (EPSG:2180) -> trójkąty i linie w układzie web
│   │   ├── building.py         # YAML budynku -> położenie, piętra, wejścia, bryła LOD1
│   │   └── interior.py         # LOD2/3: pomieszczenia, ściany z otworami drzwi, schody, stropy
│   └── web/
│       ├── gltf.py             # minimalny zapis .glb (węzły, extras, materiały)
│       ├── binary.py           # kontenery nagłówek .json + .bin
│       ├── export_campus.py    # scene, budynki, kontekst, teren, sieć, issues, katalog replayów
│       ├── export_metro.py     # replaye: przebieg ACO (trace) i linia metra z pociągami
│       ├── export_sim.py       # replay symulacji: ścieżki, odcinki na każdy dzień, stats.json
│       ├── export_walk.py      # replay ACO poziomu 1 (ruch pieszy)
│       ├── export_demand.py    # OD -> obciążenie krawędzi grafu (demand.json)
│       ├── fake.py             # --fake: syntetyczny przebieg ACO i tydzień studentów
│       ├── yaml_errors.py      # błędy walidacji YAML z numerem linii
│       ├── aerial.py           # ortofotomapa GUGiK (WMS) jako podkład
│       └── watch.py            # tryb --watch: przebudowa po zapisie pliku
│
├── scripts/                    # punkty wejścia
│   ├── 01_fetch_usos.py … 06_export_web.py   # pipeline, uruchamiany po kolei
│   ├── run_experiments.py      # seria uruchomień do walidacji (seedy, parametry)
│   ├── plot_experiments.py     # runs.csv -> wykresy w docs/figures/
│   ├── plot_extra.py           # wykresy eksperymentów dodatkowych (topologia, tunel, 2× studentów…)
│   ├── walk_aco.py             # ACO poziom 1: ruch pieszy z tłokiem
│   ├── validate_optimum.py     # luka do optimum (brute force) i granice
│   ├── validate_field.py       # pomiary terenowe vs graf
│   ├── report_metrics.py       # metryki symulowanego tygodnia
│   ├── build_slides.py         # slajdy prezentacji -> docs/prezentacje/*.html
│   └── build_site.py           # wizualizacja -> _site/ (GitHub Pages)
│
├── experiments/
│   ├── configs/                # konfiguracje eksperymentów (YAML)
│   └── results/                # [w repo] przebiegi: run.json, convergence.csv, progress.csv, runs.csv
│
├── web/                        # wizualizacja: React + three.js (React Three Fiber), TypeScript, Vite
│   ├── package.json
│   ├── index.html
│   ├── scripts/gen-types.mjs   # schemas/web/*.schema.json -> src/generated/schemas.ts
│   ├── plugins/metroData.ts    # Vite: przeładowanie danych na żywo, `npm run model` uruchamia watcher
│   ├── src/
│   │   ├── App.tsx             # układ: górny pasek, panele boczne, widok 3D, pasek stanu
│   │   ├── state/              # stan widoku (mały store), synchronizacja z adresem URL
│   │   ├── data/               # wczytywanie JSON i kontenerów binarnych, cache
│   │   ├── lib/                # układy współrzędnych (EPSG:2180 w TS), wyszukiwanie, formaty
│   │   ├── scene/              # kamery (orbita, plan, spacer), warstwy, narzędzia (pomiar), paleta
│   │   ├── ui/                 # menu replayów, wyszukiwarka, warstwy, drzewo budynków, inspektor
│   │   ├── theme.css           # wygląd (tokeny kolorów, układ)
│   │   └── generated/          # [generowane, w repo] typy TS (npm run gen:types)
│   └── public/data/            # [gitignore] dane z 06_export_web.py
│
├── docs/
│   ├── data_contracts.md       # formaty wszystkich plików między etapami
│   ├── aco.md                  # optymalizacja i wyniki, materiał do prezentacji
│   ├── literatura.md           # przegląd literatury z notatkami
│   ├── roadmap.md              # co zrobione, co zostało
│   ├── viewer_plan.md          # plan i notatki z budowy przeglądarki
│   ├── figures/                # wykresy i tabele do sprawozdania
│   └── prezentacje/            # slajdy obu prezentacji (źródła i gotowy HTML)
│
└── tests/                      # pytest, jeden plik na moduł (lista w ARCHITECTURE.md)
```

## Instalacja

Środowiskiem zarządza [uv](https://docs.astral.sh/uv/). Sam pobiera Pythona w wersji z `.python-version` i instaluje zależności dokładnie z `uv.lock`, więc każdy w zespole ma te same wersje.

```bash
# 1. instalacja uv (raz na komputer)
curl -LsSf https://astral.sh/uv/install.sh | sh                          # Linux / macOS
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"               # Windows

# 2. projekt
git clone <repo-url> metro-agh
cd metro-agh
uv sync                              # tworzy .venv i instaluje wszystko (z grupą dev)
uv run pre-commit install            # hooki przed każdym commitem
```

Zależność dodaje się przez `uv add <pakiet>` (albo `uv add --dev <pakiet>`). Commitujemy wtedy zmieniony `pyproject.toml` razem z `uv.lock`; bez aktualnego `uv.lock` CI (`uv sync --locked`) nie przejdzie.

| Obszar | Biblioteki |
|---|---|
| Dane | `requests`, `pandas`, `pyarrow`, `pydantic`, `pillow` |
| Geo i grafy | `osmnx`, `geopandas`, `shapely`, `pyproj`, `networkx` |
| Algorytmy | `numpy`, `numba` |
| Eksperymenty | `scipy`, `matplotlib`, `tqdm` |
| Dev | `pytest`, `ruff`, `pre-commit`, `jupyterlab`, `nbstripout`, `nbdime` |
| Web | `react`, `three`, `@react-three/fiber`, `three-mesh-bvh`, `vite`, `typescript` |

Wizualizacja potrzebuje Node.js (LTS): `cd web && npm install`.

### Dane z USOS i komunikacji miejskiej

`01_fetch_usos.py` korzysta tylko z publicznych źródeł AGH: anonimowych metod USOS API (`apps.usos.agh.edu.pl`: budynki, sale, pojemności) i publicznego katalogu USOSweb (plany sal, grupy przedmiotów, czyli kohorty, liczba osób w grupach i limity miejsc). Przy domyślnym `usos.scope: all` pobiera też katalog wszystkich jednostek AGH i daty wszystkich spotkań semestru, więc `usos/all/` ma wszystkie kierunki i semestry, przedmioty, grupy zajęć i spotkania w każdej sali. `--campus-only` ogranicza crawl do sal kampusu.

Nie trzeba kluczy ani logowania, a nazwiska prowadzących nie są zapisywane. Pierwszy pełny crawl to kilka tysięcy stron, czyli około godziny przy `usos.delay_s`. Potem wszystko leży w cache `data/raw/usos/`, a `--offline` przebudowuje CSV bez sieci. Crawl trzeba uruchamiać w tygodniu zajęć, bo plany sal pokazują bieżący tydzień. `01_fetch_transit.py` pobiera otwarte GTFS ZTP Kraków.

## Uruchomienie

Wyniki etapów (`data/processed/`) i przebiegi (`experiments/results/`) są w repo, więc do oglądania wizualizacji nie trzeba pobierać USOS ani liczyć pipeline'u od nowa. Pełny pipeline, krok po kroku (każdy skrypt czyta parametry z `config.yaml`):

```bash
uv run scripts/01_fetch_usos.py          # -> data/raw/usos, data/processed/usos/*.csv + usos/all/ (cały USOS)
uv run scripts/01_fetch_transit.py       # -> data/processed/transit/ (przystanki, przejazdy)
uv run scripts/02_build_campus.py        # -> data/processed/osm/ (campus.gpkg, report.md, issues.json, preview.html) + network/*.parquet
uv run scripts/03_build_demand.py        # -> population/, demand/legs, od, migrations.csv (najruchliwszy tydzień kalendarza)
uv run scripts/04_optimize.py            # -> experiments/results/best_line.json (algorytm: optimize.algorithm)
uv run scripts/05_simulate.py            # -> simulation/{no_metro,metro}/legs.parquet, schedule.parquet
uv run scripts/06_export_web.py --campus # -> web/public/data/ (kampus dla przeglądarki)
```

Eksport dla przeglądarki ma dodatkowe flagi: `--watch` przebudowuje po każdym zapisie YAML (jeden budynek razem z grafem w ok. 0,2 s), `--aerial` raz pobiera ortofotomapę GUGiK do `data/raw/aerial/` (kolejne eksporty używają kopii), a `--sample` bierze kampus testowy.

Replaye eksportuje się po `--campus`, bo pozycje stacji pochodzą ze `scene.json`:

```bash
uv run scripts/06_export_web.py --aco      # każdy experiments/results/<run_id>/ z trace.npz -> replay ACO
uv run scripts/06_export_web.py --metro    # experiments/results/best_line.json -> linia z pociągami
uv run scripts/06_export_web.py --sim      # wynik 05_simulate.py -> studenci (oba scenariusze) + statystyki
uv run scripts/05_simulate.py --showcase   # + linie z experiments/configs/showcase.yaml (k = 3, pętla k = 7, k = 10), ~15 s każda
uv run scripts/06_export_web.py --showcase # -> ich tygodnie jako osobne replaye
uv run scripts/run_experiments.py --config experiments/configs/showcase.yaml  # przebiegi ACO bez LS ze śladem co 2 iteracje (replay optymalizacji)
uv run scripts/walk_aco.py                 # ACO poziom 1: ruch pieszy w szczycie z tłokiem (po 05_simulate.py)
uv run scripts/06_export_web.py --walk     # -> replay walk-s42 (obciążenie chodników, feromon, mrówki)
uv run scripts/06_export_web.py --fake     # syntetyczny przebieg MMAS + tydzień 20 000 studentów (data/processed/fake/)
uv run scripts/06_export_web.py --fake --sample   # to samo na data/sample/campus (eksport --campus też z --sample)
```

Kampus z OpenStreetMap:

```bash
uv run scripts/02_build_campus.py --bootstrap   # + szkielety YAML nowych budynków AGH (LOD1)
uv run scripts/02_build_campus.py --refresh     # pobierz OSM ponownie (zamiast z data/raw/osm)
```

Powstają `data/processed/osm/campus.gpkg` (do otwarcia w QGIS), `preview.html` (mapa w przeglądarce) i `report.md` (lista rzeczy do sprawdzenia ręcznie). Istniejących plików w `data/campus/buildings/` skrypt nigdy nie nadpisuje.

Kampus testowy: `--sample` bierze budynki, akademiki i przystanki z `data/sample/campus/`, ale plan zajęć nadal czyta z `data/processed/usos/` i zapisuje wyniki do `data/processed/`, nadpisując śledzone pliki w `population/` i `demand/`:

```bash
uv run scripts/03_build_demand.py --sample
```

Podgląd w przeglądarce (najpierw `02_build_campus.py` i `06_export_web.py --campus`):

```bash
cd web
npm run dev                              # otwórz adres wypisany przez Vite
npm run model                            # Vite + watcher Pythona: edytuj YAML w VS Code, widok odświeża się sam
npm run model:sample                     # to samo na data/sample/campus (budynki z wnętrzami)
npm test                                 # testy jednostkowe (vitest)
npm run gen:types                        # typy TS z schemas/web, po zmianie kontraktów
```

Po zmianie modeli w `src/metro_agh/schemas/` (najpierw uzgodnić w zespole):

```bash
uv run python -m metro_agh.schemas.export   # odświeża schemas/*.schema.json
```

Eksperymenty walidacyjne. Plik eksperymentu nadpisuje wybrane klucze z `config.yaml`:

```bash
uv run scripts/run_experiments.py --config experiments/configs/k_sweep.yaml
uv run scripts/plot_experiments.py k_sweep
uv run scripts/run_experiments.py --config experiments/configs/compare_algorithms.yaml   # MMAS vs ACS vs losowe vs zachłanne
uv run scripts/plot_experiments.py compare_algorithms                                   # wykres, test Wilcoxona, zbieżność
uv run scripts/run_experiments.py --config experiments/configs/compare_algorithms_hard.yaml
uv run scripts/run_experiments.py --config experiments/configs/aco_ablation.yaml        # wrażliwość parametrów
uv run scripts/validate_optimum.py       # luka do optimum (brute force) + granice
uv run scripts/validate_field.py         # pomiary terenowe vs graf (opcjonalnie, gdy są pomiary)
uv run scripts/report_metrics.py         # metryki symulowanego tygodnia
```

Wszystkie wykresy i tabele trafiają do `docs/figures/`.

Jakość kodu:

```bash
uv run pytest                            # testy
uv run ruff check . --fix                # lint
uv run ruff format .                     # formatowanie
uv run pre-commit run --all-files        # wszystkie hooki naraz
```

## Formaty danych

Formaty plików to kontrakt między etapami i zmienia się je tylko po uzgodnieniu w zespole. Pełny opis po angielsku jest w [docs/data_contracts.md](docs/data_contracts.md), a kod kontraktów w `src/metro_agh/schemas/`.

| Plik | Co zawiera | Kto pisze |
|---|---|---|
| `data/campus/buildings/<id>.yaml` | budynek: piętra, korytarze, sale, schody, wejścia, szyb metra | ręcznie |
| `data/campus/campus.yaml` | przejścia między budynkami, poprawki OSM, przystanki (12, z GTFS) | ręcznie |
| `usos/timetable.csv` + `groups.csv`, `cohorts.csv`, `group_cohorts.csv` | plan zajęć z USOS | osoba 1 |
| `population/students.parquet`, `enrollments.parquet` | syntetyczni studenci (22 660 przy `population.n_students: auto`) i ich grupy | osoba 1 |
| `demand/legs.parquet`, `od.parquet` | każde przejście studenta / zagregowany popyt | osoba 1 |
| `network/nodes.parquet`, `edges.parquet` | graf pieszy: OSM + wnętrza + szyby metra | osoba 2 |
| `instance/instance.npz` | macierze czasów + popyt, jedyne wejście ACO | osoba 2 |
| `results/<run_id>/run.json`, `convergence.csv`, `progress.csv`, `trace.npz` | przebieg ACO, każda nowa najlepsza linia, mrówki i feromon | osoba 3 |
| `results/best_line.json`, `runs.csv` | najlepsza linia / zestawienie uruchomień | osoby 3, 5 |
| `simulation/<scenariusz>/legs.parquet`, `metro/schedule.parquet` | wynik symulacji, rozkład pociągów | osoba 4 |
| `web/public/data/**` | scena, budynki `.glb`, metro, trajektorie (binarne), ślady mrówek, statystyki | osoba 4 |

Jednostki to metry i sekundy (bez minut). `*_s` oznacza czas trwania, a `*_wt` sekundy od poniedziałku 00:00. Obliczenia idą w EPSG:2180, a przeglądarka używa układu three.js (x = wschód, y = góra, z = −północ).

## Model

### Graf

Graf pieszy kampusu z OSM (`osmnx`, `network_type="walk"`) jest połączony z grafami wnętrz budynków, generowanymi z `data/campus/buildings/*.yaml` (korytarze, drzwi sal, schody, wejścia), i z przejściami z `campus.yaml`. Budynki można opisywać na trzech poziomach szczegółu: LOD1 to bryła z OSM, LOD2 dodaje piętra, korytarze i schody, LOD3 sale. Wszystkie budynki kampusu są w LOD1; LOD2 i LOD3 są tylko w `data/sample/campus`. Kandydat na stację to szyb pod głównym wejściem budynku (`metro_shaft: true`). Przejazd pociągiem nie jest krawędzią grafu, jego czas liczy się analitycznie.

### Czas przejścia z metrem

```
t = dojście do szybu + zejście szybem + czekanie (headway / 2)
  + tunel / v_metra + postoje na stacjach pośrednich
  + wyjście szybem + dojście od szybu do sali
```

Student jedzie metrem tylko wtedy, gdy to szybsze niż dojście pieszo (minimum z Dijkstry). Dojścia liczą się od budynku do budynku (w LOD1 od głównego wejścia), a w budynkach z wnętrzem LOD3 od sali do sali, razem ze schodami. Parametry są w `config.yaml` (`time_model`, `metro`). Linia może być otwarta (`line`) albo zamknięta (`loop`).

### Funkcja celu

Suma czasów wszystkich przejść wszystkich studentów w modelowanym tygodniu, minimalizowana.

### ACO (MAX-MIN Ant System)

Węzłami są kandydaci na stacje, czyli wejścia do budynków. Mrówka buduje linię z k stacji i wybiera kolejną z prawdopodobieństwem proporcjonalnym do τ^α · η^β, gdzie heurystyka η to popyt w pobliżu kandydata podzielony przez odległość od poprzedniej stacji. Feromon odkłada tylko najlepsza mrówka (iteracji albo globalnie), a τ jest ograniczone do przedziału [τ_min, τ_max].

### Pozostałe algorytmy (`optimize.algorithm` w `config.yaml`)

- ACS (Ant Colony System): z prawdopodobieństwem `q0` mrówka bierze najlepszą następną stację. Każdy krok mrówki zbliża feromon na danej parze do τ0 (lokalne parowanie `xi`), więc mrówki jednej iteracji rozchodzą się po różnych liniach. Feromon odkłada tylko najlepsza dotąd linia.
- Losowe (`random`): tyle losowych linii, ile zbudowałyby mrówki (`n_ants × n_iterations`).
- Zachłanne (`greedy`): najpierw najlepsza para stacji, potem k − 2 razy stacja i miejsce w linii, które najbardziej obniżają funkcję celu.
- Local search (`optimize.local_search`, domyślnie włączone): najlepsza linia iteracji jest poprawiana (wymiana stacji na inną, zamiana dwóch, przestawienie jednej), dopóki któryś ruch pomaga. W MMAS i ACS działa to jak u Stützlego i Hoosa, w losowym daje multi-start local search, a w zachłannym poprawia końcową linię. Mrówki bez local search też wygrywają z losowymi liniami (k = 5: 11,42 % wobec 9,68 %, przy każdym seedzie), ale optimum znajdują niezawodnie dopiero z nim.
- Budżet (`optimize.max_evaluations`): każdy algorytm stochastyczny ocenia tę samą liczbę różnych linii, a liczba iteracji jest wtedy tylko górną granicą.
- Brute force: każda linia raz, optimum dokładne. Działa tylko na małych instancjach (`optimize.brute_force_max_lines`), bo kampus przy k = 5 ma ok. 2·10⁸ linii.

## Walidacja

| # | Test | Cel | Gdzie |
|---|---|---|---|
| 1 | ACO vs brute force (podinstancje: 12 kandydatów, k = 4) | czy ACO znajduje optimum, luka % | `validate_optimum.py` → `gap_to_optimum.png` |
| 2 | ACO vs losowe vs zachłanne, 30 seedów, ten sam budżet ewaluacji, z local search i bez; też k = 10 | przewaga metody; wykres punktowy, test Wilcoxona | `compare_algorithms(_hard).yaml` |
| 3 | Krzywe zbieżności MMAS vs ACS (vs losowe) | zachowanie algorytmu | `compare_algorithms_convergence.png` |
| 4 | Analiza wrażliwości: liczba mrówek, iteracji, α, β, ρ; liczba stacji k | stabilność wyniku | `aco_ablation.yaml`, `k_sweep.yaml` |
| 5 | Pomiary terenowe ~10 tras vs czasy z grafu | wiarygodność modelu świata (MAE) | pominięte; narzędzie gotowe: `validate_field.py` |
| 6 | Granice: bez metra (baseline) i teleportacja (dolne ograniczenie) | sanity check | `validate_optimum.py` → `bounds.csv`, `best_line.json` |

Pomiarów terenowych nie wykonaliśmy, więc czasy przejść z grafu są niezweryfikowane (ograniczenia opisuje sprawozdanie). Gdyby powstały, trafiają do `data/validation/field_measurements.csv` w formacie `route_id, from_key, to_key, measured_s, date, who, notes`, gdzie `from_key` to budynek (`D-17`) albo sala (`D-17/1.38`).

`report_metrics.py` zapisuje do `simulation_metrics.csv` metryki tygodnia:

- zaoszczędzone studento-minuty;
- liczbę spóźnionych przejść, czyli przejść między zajęciami dłuższych niż przerwa (takie przejście zaczyna się z końcem zajęć, więc oba odsetki są równe);
- liczbę spóźnionych zajęć. Zajęcia to dzień, miejsce i godzina rozpoczęcia, a miejscem jest budynek (sala tylko w budynkach z wnętrzem LOD3, których na kampusie na razie nie ma). Zajęcia są spóźnione, gdy choć jeden student dociera po ich starcie.

## Wizualizacja

Aplikacja w `web/` jest napisana w React + three.js (React Three Fiber), TypeScript i Vite, z `three-mesh-bvh` do szybkiego raycastingu (wybór sal, kolizje kamery we wnętrzach). Odtwarza gotowe dane z `web/public/data/`, a wszystkie obliczenia robi Python.

- Zakładki: Campus (przegląd OSM i budynków), Building (jeden budynek, modelowanie), Network (graf pieszy), Metro, Simulation.
- Menu Replays wybiera, co odtworzyć. Każdy przebieg ACO i każda symulacja są eksportowane do `web/public/data/replays/<id>/`.
- Kampus 3D: budynki z plików `.glb`, wejście do środka i chodzenie po piętrach.
- Metro: szyby pod wejściami, perony, tunele i pociągi kursujące według rozkładu.
- Ok. 20 500 studentów odtwarzanych z danych binarnych, z suwakiem dnia i godziny. Kolor mówi, czy student idzie, czeka na pociąg, czy jedzie.
- Przełącznik bez metra / z metrem / obok siebie (dwie połówki widoku, jedna kamera). Zakładka Stats pokazuje zaoszczędzone godziny, wykres dla każdej godziny, użycie stacji i pary miejsc z największą oszczędnością.
- Animacja mrówek z `trace.npz`: kandydaci jako cylindry, trasy mrówek i feromon.

### Sterowanie

- `/` szukaj (także sal, np. `D-17/1.38`), `F` pokaż zaznaczenie, `Esc` odznacz.
- `1` / `2` / `3` kamera 3D / plan / spacer. W spacerze: WASD, Shift bieg, kółko prędkość, Spacja i Ctrl (lub C) lot w górę i w dół, także do metra, G powrót do chodzenia, Esc wyjście.
- W 3D lewy przycisk obraca wokół punktu pod kursorem, prawy lub środkowy przesuwa, trzymając ten punkt, a kółko przybliża do kursora. Kamera może zejść pod ziemię; `X` robi grunt przezroczystym (widać metro i czekających na peronach).
- Odtwarzacz: spacja start / pauza, `←` / `→` 15 min (z Shift godzina), `Shift+PageUp` / `Shift+PageDown` poprzedni / następny blok zajęć, `Home` / `End` początek / koniec dnia. Klik na studenta pokazuje jego dzień w zakładce Student.
- `PageUp` / `PageDown` zmienia piętro wybranego budynku.
- `M` pomiar. `R` trasa: zakładka Route pokazuje najszybszą drogę między salą, budynkiem, przystankiem lub dowolnym punktem grafu, z podziałem na odcinki na zewnątrz, w środku i na schodach.
- `\` ukrywa panele, `P` włącza tryb prezentacji (tylko widok i odtwarzacz), `S` zapisuje zrzut ekranu (PNG z etykietami), `?` pokazuje listę skrótów, `` ` `` licznik klatek (fps, wywołania rysowania).
- Alt+klik kopiuje lokalne współrzędne `[x, y]` budynku, Alt+Shift+klik zbiera łamaną, a `Enter` kopiuje ją w formacie YAML.

Widok (zakładka, zaznaczenie, piętro, kamera, replay) jest zapisany w adresie URL, więc przeładowanie strony go nie gubi. `#stage=1` pokazuje wizualizację w wersji z etapu 1, bez wykresów na żywo, zakładki Stats i replayów z etapu 2 (`web/src/lib/stage.ts`).

Żeby wejść do budynku, zaznacz go i kliknij Enter w inspektorze (albo `PageUp`). Zakładka Building wyszarza resztę kampusu i przecina wybrane piętro na wysokości 1,2 m jak rzut architektoniczny. Widok Plan jest wtedy obrócony do osi budynku.

## Strona projektu (GitHub Pages)

**https://kpustelnik.github.io/natural_ai/** to sama wizualizacja 3D z prawdziwymi danymi. Slajdy prezentacji nie są publikowane; gotowe pliki HTML leżą w `docs/prezentacje/`.

Stronę buduje `.github/workflows/pages.yml` przy każdym pushu na `main`, z zacommitowanych danych: eksport `06_export_web.py`, build viewera i `scripts/build_site.py`. Jednorazowo trzeba ustawić Settings → Pages → Source: GitHub Actions. Lokalny podgląd: komendy z nagłówka `scripts/build_site.py`, potem `python -m http.server -d _site`.

## Zasady pracy w repo

- Na `main` trafia się tylko przez Pull Request, a CI (ruff, pytest, build `web/`) musi przejść.
- Gałęzie nazywamy `feat/<co>` albo `fix/<co>`, np. `feat/aco-mmas`.
- Parametry są tylko w `config.yaml`, nigdy w kodzie.
- Danych z `data/raw` nie commitujemy (sam cache USOS ma ~750 MB). Wyniki etapów `data/processed/` (poza `fake/` i `showcase/`) i przebiegi `experiments/results/` są w repo, ale wszystko musi dać się odtworzyć skryptami.

## Podział pracy

| Osoba | Zakres | Katalogi |
|---|---|---|
| 1 | Dane z USOS, macierz OD | `src/metro_agh/usos`, `demand` |
| 2 | Kampus z OSM, graf, model czasu | `campus`, `network` |
| 3 | ACO i baseline'y | `aco`, `baselines`, `tests` |
| 4 | Wizualizacja, eksport | `web`, `export`, `simulation` |
| 5 | Eksperymenty, pomiary, literatura, sprawozdanie | `experiments`, `docs` |

Co jest zrobione i co zostało: [docs/roadmap.md](docs/roadmap.md).

## Dane i licencje

- Mapa i budynki: © współtwórcy OpenStreetMap, licencja ODbL.
- Plany zajęć pochodzą z USOS AGH i są używane wyłącznie w celach dydaktycznych. Repozytorium nie przechowuje danych osobowych, tylko zagregowany popyt na poziomie grup.
