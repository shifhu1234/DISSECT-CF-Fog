# Ág: `FL-Module`

> **Állapot-összefoglaló:** A `FL-Module` (remote referencia: `origin/FL-Module`, commit: `00a60fd`) egy **már beolvasztott, elavult (történeti) ág**. 2025-09-02-án be lett merge-elve a `master` ágba (`4583577`, PR #29), így a `master`-hez képest **0 egyedi commitot** tartalmaz (`git log master..origin/FL-Module` üres).

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok:**
  - `00a60fd` — **2025-09-02** (`First working version of the FL Module`, szerző: `WilsonFernandoSZTE`).
  - Szülő commit: `364895e` — **2025-08-06** (`Merge pull request #28 from sed-inf-u-szeged/fix-capacity-overflow`).
  - Beolvasztás a `master`-be: `4583577` — **2025-09-02** (`Merge pull request #29 from sed-inf-u-szeged/FL-Module`).
  - A `master` utolsó állapotához (`6fdee6f`, 2026-12-14) képest az ág **több mint 15 hónappal le van maradva**.
- **Mivel tud többet a `master`-nél?**
  - **Semmivel.** Minden, amit ez az ág létrehozott, már része a `master` ágnak (és ott azóta jelentősen tovább lett fejlesztve).
- **Mit vezetett be eredetileg (történeti szerep)?**
  - A centralizált Federated Learning (FL) modul első prototípusát (`hu.u_szeged.inf.fog.simulator.fl` + `fl.demos`): egyetlen központi `FLAggregator` (FedAvg szintetikus mintaszám-súlyozással, szerveroldali Gaussian DP, absztrahált secure aggregation uplink többletköltséggel, DL/UL tömörítés, timeout és korai aggregáció), `FLOrchestrator`, `FLEdgeDevice`, eseményosztályok (`GlobalModelBroadcastEvent`, `LocalTrainingEvent`, `ParameterUploadEvent`, `RoundTimeoutEvent`, `EvaluationEvent`) és egy alap demó (`FLSimulationExample`).
- **Mivel tud kevesebbet a `master`-nél?**
  - **Önállóan nem fordul le:** a `00a60fd` commitban 7 FL fájl importálja a `hu.u_szeged.inf.fog.simulator.util.SimRandom` osztályt, amely ezen az ágon még nem létezik, valamint a `FLAggregator` meghívja a `ComputingAppliance(String id)` konstruktort, amely szintén csak később került be a `master` ágba.
  - Hiányzik belőle minden 2025. szeptember utáni FL fejlesztés:
    - A centralizált FL későbbi javításai és bővítései (`bce25cc`, `SimRandom`, `EnergyDataCollectorFL`, `FLHolographicUseCase*`, `FLSimulationExample_S1`–`S4`, `LPDS_FL_*.xml`).
    - A teljes decentralizált Gossip FL és hierarchikus FL alrendszer (PR #37 `fl`, PR #40 `fix/flaggregator-merge`): `FLHierarchicalSupervisor`, `FLLearningSource`, `fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/cosim/trackb/*`, `fl/run/*`, `SplitMix64`, `PhysicalMachine` natív CPU belépési pont, valamint az összes FL egység- és integrációs teszt.
    - A Python PyTorch tanítási harness (`harness/`), elemző pipeline (`analysis/`), YAML forgatókönyvek (`scenarios/`), kampányfuttató (`tools/run_campaign.sh`), referencia artefactok (`artefacts/`) és `REPRODUCE.md`.
  - Hiányoznak a nem-FL `master` fejlesztések is: ágens-alapú Simulated Annealing és forecaster worker pool (PR #33), `prediction` modul cross-platform javításai (`edc5224`) és az OpenStreetMap tile-szolgáltató javítása (PR #39).

---

## Technológiai és verzióeltérések

- **`simulator/pom.xml`:**
  - Java verzió (`11`) és Maven plugin-készlet megegyezik a `master` ággal.
  - **Hiányzó függőség a `master`-hez képest:** `org.apache.commons:commons-math3:3.6.1` (ezt csak később adták hozzá a `master`-en a Gossip FL gráf-Laplacian $\lambda_2$ számításhoz).
- **`executor/pom.xml`:** Teljes mértékben megegyezik a `master` ággal.
- **`predictor-ui/scripts/requirements.txt`:** Régebbi Python csomagverziókat rögzít a `master`-hez képest (7 csomagverzió frissült azóta a `master`-en).
- **`harness/` (Python 3.12 / PyTorch):** Nem létezik ezen az ágon.
- **Hatás a `master` ismert build/teszt hibáira:**
  - **Fordítási hiba (súlyosabb, mint a `master` hibája):** Az ág a `compile` fázisban elbukik a hiányzó `SimRandom` osztály és `ComputingAppliance(String)` konstruktor miatt, így a tesztfázisig sem jut el.
  - A `master`-ről ismert `FeatureManagerTest` `NullPointerException` (`PredictionConfigurator.sqLiteManager is null`), a 2022 körüli Checkstyle warning, valamint a két időzítés-érzékeny DISSECT-CF teszt (`ParallelUsageTest`, `PowerMeterTest`) gyökéroka ezen az ágon is jelen van.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

> **Figyelmeztetés:** A `FL-Module` ág a hiányzó `SimRandom` és `ComputingAppliance(String)` definíciók miatt **nem fordítható le közvetlenül**. A működő centralizált (és gossip/hierarchikus) FL szimuláció futtatásához a `master` ágat kell használni. Az alábbi parancsok az ág lekérését és a `FLSimulationExample` futtatásának módját mutatják.

### Klónozás és ág lekérése

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout FL-Module
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout FL-Module
```

### Build, futtatás és tesztelés

*(A `FL-Module` ágon az alábbi Maven fordítás `cannot find symbol: class SimRandom` és `constructor ComputingAppliance(String)` hibával megáll; a futtatható változat a `master` ágon érhető el `git checkout master` után.)*

**Linux (bash/zsh):**
```bash
cd simulator
mvn clean package -Dtest='!FeatureManagerTest' -Dcheckstyle.skip=true
mvn test -Dtest='!FeatureManagerTest'
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.fl.demos.FLSimulationExample
```

**Windows (PowerShell):**
```powershell
cd simulator
mvn clean package "-Dtest=!FeatureManagerTest" "-Dcheckstyle.skip=true"
mvn test "-Dtest=!FeatureManagerTest"
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.fl.demos.FLSimulationExample
```

### Leállítás

- A `FLSimulationExample` konzolos, diszkrét eseményvezérelt batch futás: az eseménysor kiürülésekor automatikusan terminál.
- Futás közbeni megszakítás Linuxon és Windowson egyaránt: `Ctrl+C` (`SIGINT`).

---

## Érintett és új fájlok ezen az ágon

A `git diff master...origin/FL-Module` eredménye **üres** (az ág teljes egészében benne van a `master`-ben). Az alábbi lista az ág egyetlen saját commitja (`00a60fd`, a `364895e` szülőhöz képest) által érintett fájlokat mutatja:

- **Módosított meglévő fájlok:**
  - *(Nincs — a `00a60fd` commit nem módosított meglévő fájlokat.)*
- **Újonnan létrehozott fájlok (történeti `00a60fd` commit, mára mind megtalálható és továbbfejlesztett a `master`-en):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/EvaluationEvent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLAggregator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLEdgeDevice.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLModelUpdate.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLOrchestrator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/GlobalModelBroadcastEvent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/LocalTrainingEvent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/ParameterUploadEvent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/RoundTimeoutEvent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/demos/FLSimulationExample.java`

---

## Összefüggések és átfedések más ágakkal

- A `REPO_MAPS/HU/` mappában jelenleg kizárólag a `master_REPO_MAP_hu.md` érhető el, más mellékágak térképe még nem készült el.
- **`master` ág:** Teljes, 100%-os funkcionális és történeti átfedés. A `FL-Module` a `master`-en lévő Federated Learning alrendszer közvetlen őse (beolvasztva PR #29-ben, majd továbbfejlesztve a `bce25cc` commitban, valamint a `fl` ágból érkező PR #37-ben és PR #40-ben).

---

## Redundáns adatok és kódduplikációk

- Maga a `00a60fd` commit tiszta volt: nem tartalmaz `*V2` / `*Custom` másolt osztályokat, sem feleslegesen duplikált konfigurációs vagy adatfájlokat.
- **Repó-szintű redundancia:** Maga a `origin/FL-Module` ág teljes egészében redundáns, mivel minden kódja már integrálva lett a `master` ágba, jelenlegi állapotában pedig nem is fordítható le.

---

## Várható merge-ütközések (konfliktusok)

- **`origin/FL-Module` → `master` irányban:** **0 ütközés** — a `git merge origin/FL-Module` eredménye `Already up to date.`, mert a `00a60fd` commit már a `master` előzményeinek része.
- **`master` → `FL-Module` irányban:** Szintén **0 ütközés** — tiszta fast-forward frissítés lenne.

---

## Integrációs / Merge terv

1. **Nincs szükség merge-re:** Az ág teljes tartalma már be van olvasztva a `master` ágba (`4583577`, 2025-09-02), és minden funkciója továbbfejlesztett, működő, tesztelt formában megvan a `master`-en.
2. **Ág takarítása (archiválás és törlés):**
   - Ha az FL modul legelső prototípusát történeti referenciaként meg kívánják őrizni, érdemes egy könnyű vagy annotált Git taget helyezni a `00a60fd` commitra (pl. `archive/fl-module-v1`).
   - Ezt követően a `origin/FL-Module` remote ág biztonságosan törölhető (`git push origin --delete FL-Module`), hogy ne zavarja meg a fejlesztőket egy elavult, nem forduló ág.
3. **További FL fejlesztések:** Minden további Federated Learning fejlesztést és kísérletet a `master` ágból kiindulva célszerű végezni.
