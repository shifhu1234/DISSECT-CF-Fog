# Ág: `gh-pages`

> **Állapot-összefoglaló:** A `gh-pages` (remote referencia: `origin/gh-pages`, utolsó commit: `12255a1`) egy **árva (orphan) dokumentációs ág**, amelynek **nincs közös Git-előzménye (`merge-base`) a `master` ággal**. Nem tartalmaz Java/Python szimulátorkódot, hanem a projekt **Jekyll (`just-the-docs`) alapú GitHub Pages oktató- és dokumentációs weboldalát** (`https://sed-inf-u-szeged.github.io/DISSECT-CF-Fog`) és annak GitHub Actions telepítési folyamatát tárolja.

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok (összesen 12 commit):**
  - Első commit: `a0fed61` — **2025-11-17** (`gh-pages branch init`).
  - Főbb mérföldkövek:
    - `822771e` — **2026-03-02** (`Website structure built`)
    - `a1a42b2` — **2026-03-02** (`Add GitHub Actions workflow for Jekyll deployment`)
    - `5dd9f4b` — **2026-03-31** (`Basics v1.0`)
    - `5655fa7` — **2026-05-06** (`reworked introduction, needs feedback`)
    - `8bcbced` — **2026-05-11** (`added structure for future expansion for modules, updated home page figure, added resources page to basics`)
    - `12255a1` — **2026-05-12** (`added utilities page, placeholders for extension, map and timeline images for iot and fog sim examples, have child pages shown at all time`)
  - A `master` utolsó commitjához (`6fdee6f`, 2026-12-14) képest ~7 hónapja nem frissült.
- **Mivel tud többet a `master`-nél?**
  - **Interaktív, webes dokumentációs és tutorial portál (Jekyll + `just-the-docs`):** Strukturált, kereshető oktatóoldal a `DISSECT-CF-Fog` alapjainak bemutatására.
  - **Kidolgozott alaptutorialok (`basics/`):** 8 részletes Markdown útmutató (`Introduction`, `Resources`, `Timed_Deferred`, `Repository`, `IaaS_Service`, `VM_ComputeTask`, `IoTSim`, `FogSim`), bevezető főoldal (`index.md`), környezetbeállítási leírás (`setup.md`) és segédosztály-ismertető (`utilities.md`: `AgentVisualiser`, `MapVisualiser`, `TimelineVisualiser`, `SimRandom`, `EnergyDataCollector`).
  - **Automatizált GitHub Pages CI/CD pipeline:** `.github/workflows/gh-pages.yaml` workflow a Jekyll oldal automatikus buildelésére és közzétételére.
  - **Vizuális anyagok és egyéni navigáció:** Architektúradiagram forrásfájl (`assets/dissect_cf_fog_architecture.drawio`), 13 illusztráció/képernyőkép (`assets/images/*`), valamint egyedi JS szkript (`assets/js/expand-nav.js` + `_includes/head_custom.html`) az oldalsáv almenüinek állandó nyitva tartásához.
  - **Bővítési váz (placeholder oldalak):** 7 modul/bővítmény előkészített szekciója (`blockchain`, `converter`, `executor`, `federated_learning`, `predictor`, `predictor_ui`, `smart_grid`).
- **Mivel tud kevesebbet a `master`-nél?**
  - **Nem tartalmaz szimulátor- vagy alkalmazáskódot:** A `simulator/`, `harness/`, `analysis/`, `scenarios/`, `tools/`, `artefacts/`, `executor/`, `predictor-ui/`, `webapp/`, `converter/` mappák és a `REPRODUCE.md` nem léteznek ezen az ágon (tervezetten, mivel ez kizárólag a GitHub Pages weboldal ága).
  - **Félkész dokumentációs tartalom:** A 7 modul- és bővítményszekció jelenleg csak 1-2 mondatos helyőrző (`index.md`).
  - **Elavult részletek a `master` legfrissebb állapotához képest:** A `setup.md` továbbra is a nem létező `hu.u_szeged.inf.fog.simulator.demo.IoTSimulation` osztályra hivatkozik, nem említi a `master`-en lévő `FeatureManagerTest` build-kerülőutat, és a `federated_learning/` szekció még nem dokumentálja a Gossip/hierarchikus FL és Python PyTorch ko-szimulációs keretrendszert.

---

## Technológiai és verzióeltérések

- **Teljesen eltérő technológiai stack a `master`-hez képest (Ruby/Jekyll, Java/Maven/Python/Node.js nélkül):**
  - **Ruby:** `3.1` (a `.github/workflows/gh-pages.yaml` CI definíció alapján, `ruby/setup-ruby@v1`).
  - **Függőségek (`Gemfile`):**
    - `jekyll` `~> 4.4.1`
    - `just-the-docs` `0.12.0` (rögzített téma-verzió)
    - `logger`
    - `wdm` `>= 0.1.0` (Windows fájlváltozás-figyeléshez)
  - **CI/CD (`.github/workflows/gh-pages.yaml`):** `actions/checkout@v4`, `ruby/setup-ruby@v1`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4` (`ubuntu-latest` runneren).
  - **Licenc eltérés:** A gyökérben lévő `LICENSE` fájl ezen az ágon **MIT License (`Copyright (c) 2022 just-the-docs`)**, míg a `master` ág **GNU GPLv3** licencű.
- **Hatás a `master` ismert build/teszt hibáira:**
  - Nem érinti a `master` Java/Maven buildjét, így a `FeatureManagerTest` NPE hibát, a 2022 Checkstyle warningot és a két flaky timeout tesztet (`ParallelUsageTest`, `PowerMeterTest`) sem javítja, sem nem rontja el.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

**Előfeltétel:** Telepített **Ruby 3.1+** és **Bundler** (`gem install bundler`).

### Klónozás és ág lekérése

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout gh-pages
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout gh-pages
```

### Függőségek telepítése, build, lokális indítás és ellenőrzés

**Linux (bash/zsh):**
```bash
bundle install
bundle exec jekyll build -d _site
bundle exec jekyll serve
```

**Windows (PowerShell):**
```powershell
bundle install
bundle exec jekyll build -d _site
bundle exec jekyll serve
```

*(A lokális előnézeti szerver sikeres indítás után a `http://localhost:4000/DISSECT-CF-Fog/` címen érhető el; a `bundle exec jekyll build -d _site` parancs a statikus oldal fordíthatóságát és a Liquid/Markdown szintaxist ellenőrzi, külön automatizált tesztkészlet nincs az ágon.)*

### Leállítás

- A lokálisan futó Jekyll szerver (`bundle exec jekyll serve`) Linuxon és Windowson egyaránt `Ctrl+C` (`SIGINT`) billentyűkombinációval állítható le.

---

## Érintett és új fájlok ezen az ágon

Mivel a `gh-pages` árva ág, a `master` ághoz képest az összes fájl független; 3 gyökérfájl neve egyezik meg a `master` ágon lévő fájlokkal (teljesen eltérő tartalommal), a többi 40 fájl kizárólag ezen az ágon létezik.

- **Módosított meglévő fájlok (névütközéses közös útvonalak a `master`-rel, teljesen eltérő tartalommal):**
  - `.gitignore` *(Jekyll/Bundler ignore szabályok)*
  - `LICENSE` *(MIT — `just-the-docs` sablon licenc, a `master` GPLv3 licence helyett)*
  - `README.md` *(a dokumentációs weboldal fejlesztői leírása)*
- **Újonnan létrehozott fájlok (40 db, kizárólag a `gh-pages` ágon):**
  - **Konfiguráció, build és CI/CD:**
    - `.github/workflows/gh-pages.yaml`
    - `Gemfile`
    - `_config.yml`
    - `_includes/head_custom.html`
    - `assets/js/expand-nav.js`
  - **Fő dokumentációs oldalak:**
    - `index.md`
    - `setup.md`
    - `utilities.md`
  - **Alaptutorialok (`basics/`):**
    - `basics/index.md`
    - `basics/Introduction.md`
    - `basics/Resources.md`
    - `basics/Timed_Deferred.md`
    - `basics/Repository.md`
    - `basics/IaaS_Service.md`
    - `basics/VM_ComputeTask.md`
    - `basics/IoTSim.md`
    - `basics/FogSim.md`
  - **Modul- és bővítmény-helyőrzők:**
    - `blockchain/index.md`
    - `converter/index.md`
    - `executor/index.md`
    - `federated_learning/index.md`
    - `predictor/index.md`
    - `predictor_ui/index.md`
    - `smart_grid/index.md`
  - **Ábrák és bináris assetek (`assets/`):**
    - `assets/dissect_cf_fog_architecture.drawio`
    - `assets/images/AgentVisualiser_example.png`
    - `assets/images/dcf-logo-min.png`
    - `assets/images/dcfarc.jpg`
    - `assets/images/events.jpg`
    - `assets/images/fog_sim_map.png`
    - `assets/images/fog_sim_timeline1.png`
    - `assets/images/fog_sim_timeline2.png`
    - `assets/images/fogtop.jpg`
    - `assets/images/home_architecture.png`
    - `assets/images/iaas.png`
    - `assets/images/iot.png`
    - `assets/images/iot_sim_map.png`
    - `assets/images/iot_sim_timeline.png`

---

## Összefüggések és átfedések más ágakkal

- **`master` (`master_REPO_MAP_hu.md`):**
  - Nincs forráskód-átfedés, de tartalmi hivatkozási kapcsolat van: a tutorial oldalak közvetlenül a `master` ág GitHub-fájljaira (`simulator/.../demo/simple`, `util/*`, `fl/`) linkelnek.
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - Közvetett kapcsolat: a `federated_learning/index.md` a `master` ág `fl/` csomagjára mutat (amelybe a `FL-Module` már korábban beolvadt).
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - Nincs fájl-átfedés; az `index.md` továbbra is a külső `andrasmarkus/DISSECT-CF-Fog-WebApp` repóra hivatkozik (a `master`-rel összhangban, nem a `webadmin-refactor` monorepó szerkezetével).
- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - Nincs funkcionális vagy fájl-szintű átfedés.
- **További remote ágak:** A `blockchain/index.md` kifejezetten a `feature/distributed-ledger` ágra hivatkozik.

---

## Redundáns adatok és kódduplikációk

- **Nincs kódduplikáció:** Nem tartalmaz `*V2` / `*Custom` másolt osztályokat vagy duplikált szkripteket.
- **Nagyméretű, optimalizálatlan PNG képfájlok Gitben:**
  - `assets/images/iot_sim_map.png` (**~6,26 MB**) és `assets/images/fog_sim_map.png` (**~5,87 MB**) — ez a két fájl önmagában ~12,1 MB-ot tesz ki a ~13,8 MB-os teljes `assets/` mappából; WebP/JPEG formátumra vagy tömörített PNG-re konvertálva nagyságrendekkel csökkenthető a repó mérete és az oldal betöltési ideje.
- **Dokumentációs duplikáció és elcsúszás (`setup.md` vs. `master:simulator/README.md`):**
  - A `setup.md` tartalma másolja a `simulator/README.md` CLI/telepítési útmutatóját, beleértve a nem létező `IoTSimulation` osztálynevet is.
- **Kisebb konfigurációs maradványok:**
  - A `.gitignore` tartalmaz egy `/simulator` sort (valószínűleg lokális tesztelés maradványa), valamint a `Gemfile.lock` törölve és kizárva lett (`de40d14`), ami csökkenti a CI-buildek determinisztikusságát.
  - A `LICENSE` a `just-the-docs` sablon MIT licencét tartalmazza a projekt GPLv3 licence helyett.

---

## Várható merge-ütközések (konfliktusok)

- A szabványos `git merge origin/gh-pages` a `master` ágba **azonnal hibával leáll** (`fatal: refusing to merge unrelated histories`), mert a két ágnak nincs közös őse.
- `--allow-unrelated-histories` használata esetén **3 gyökérszintű `add/add` tartalmi ütközés** lépne fel:
  1. `.gitignore`
  2. `LICENSE` (GPLv3 vs. MIT `just-the-docs`)
  3. `README.md` (projekt README vs. GitHub Pages README)
- Emellett egy közvetlen merge a `master` gyökerébe keverné a Jekyll konfigurációs és tartalmi fájlokat (`_config.yml`, `Gemfile`, `index.md`, `basics/`, `assets/`), ami nem kívánatos.

---

## Integrációs / Merge terv

1. **Ne olvaszd be közvetlenül a `master` gyökerébe:** A `gh-pages` ág rendeltetésszerűen különálló GitHub Pages dokumentációs ág; a kód- és weboldal-előzmények elválasztása érdekében érdemes önálló árva ágként megtartani.
2. **Alternatíva (ha egységes, `master`-alapú karbantartás a cél):**
   - A Jekyll oldal fájljait (a gyökér `.gitignore`, `LICENSE` és `README.md` kihagyásával) egy dedikált `docs/` almappába érdemes átemelni a `master` ágon.
   - A `.github/workflows/gh-pages.yaml` workflow-t át kell állítani úgy, hogy a `master` ág `docs/**` változásaira induljon (`working-directory: docs`), és továbbra is GitHub Actions (`deploy-pages@v4`) útján publikáljon — ezután a külön `gh-pages` ág nyugdíjazható.
3. **Ajánlott tisztítások a `gh-pages` tartalmán (akár külön ágon, akár `docs/` alatt marad):**
   - A két ~6 MB-os térképkép (`assets/images/iot_sim_map.png`, `assets/images/fog_sim_map.png`) tömörítése vagy WebP/JPEG formátumba konvertálása.
   - A `LICENSE` tisztázása (a projekt GPLv3 licencének vagy kettős licenc-megjegyzésnek a feltüntetése) és a felesleges `/simulator` sor eltávolítása a `.gitignore`-ból.
   - A `setup.md` frissítése a helyes demó osztálynévvel (`IoTSimulationExample` / `FogSimulationExample`) és a `master` aktuális build-tudnivalóival, majd a 7 helyőrző moduloldal fokozatos kitöltése.
