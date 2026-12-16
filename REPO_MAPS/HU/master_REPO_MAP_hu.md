# Alap ág (`master`) áttekintése

## Mi ez a projekt?
A **DISSECT-CF-Fog** a Szegedi Tudományegyetem Szoftverfejlesztés Tanszékének IoT Cloud Kutatócsoportja által 2016 óta fejlesztett, diszkrét eseményvezérelt (discrete-event) szimulációs keretrendszer a **Cloud-to-Thing (IoT–Fog–Cloud) kontinuum** modellezésére és elemzésére. A projekt a [DISSECT-CF](https://github.com/kecskemeti/dissect-cf) IaaS felhőszimulátorra épül, és olyan problémák vizsgálatára szolgál, mint az offloading és erőforrás-allokációs stratégiák kiértékelése, IoT workflow-k ütemezése, eszközmobilitás és energiafogyasztás (beleértve a megújuló energiaforrásokat) modellezése, valós felhőszolgáltatói (AWS, Azure, IBM) költségszámítás, idősor-alapú terhelés-előrejelzés, valamint a `master` ágon bevezetett **decentralizált (gossip), centralizált és hierarchikus Federated Learning (FL) ko-szimuláció** explicit hálózati topológiák felett.

---

## Fő funkciók és modulok

### Repó-szintű modulok
| Modul / Könyvtár | Szerep |
| :--- | :--- |
| `simulator/` | A projekt magja: önállóan is futtatható Java-alapú diszkrét eseményvezérelt IoT–Fog–Cloud és FL szimulátor. |
| `harness/` | Python (PyTorch) alapú Pass-2 tanítási harness és ko-szimulációs worker (centralizált, hierarchikus és gossip FL módok, adathalmaz-particionálás, aláírás-generálás, fidelity-ellenőrzés). |
| `analysis/` | Python elemző, kalibráló, statisztikai, Pareto- és ábrageneráló szkriptek (`report.py`, `campaign.py`, `figures.py`, `stats.py`, `calibration.py`, `pareto.py`, `tid_gap.py`). |
| `scenarios/` | YAML forgatókönyv-definíciók az FL kísérleti kampányhoz (`V.yaml`, `S1.yaml`–`S6.yaml`, `S1_smoke.yaml`). |
| `tools/` | Kampányvezérlő szkript (`run_campaign.sh`) a teljes, szakaszolt és folytatható FL kísérletsorozat futtatásához. |
| `artefacts/` | Referencia mérési eredmények (`artefacts/paper/`) és fidelity diagnosztikai csomagok (`artefacts/evidence/`) a publikált eredmények reprodukálásához. |
| `executor/` | Spring Boot alapú háttérszolgáltatás, amely MongoDB/GridFS-ből tölt le és futtat a webalkalmazással létrehozott szimulációs feladatokat. |
| `predictor-ui/` | Electron + Angular asztali alkalmazás (`ui/`) és Python ML/idősor-előrejelző szkriptek (`scripts/` — ARIMA, Holt-Winters, Linear Regression, Random Forest, SVR, LSTM). |
| `webapp/` | Hivatkozás a külső Angular webalkalmazás repójára (`DISSECT-CF-Fog-WebApp`). |
| `converter/` | Hivatkozás a külső CloudSim/iFogSim konverter repójára (`Convert-To-DISSECT-CF-Fog`). |

### A `simulator` fő Java csomagjai
- **`hu.mta.sztaki.lpds.cloud.simulator.*`**: Beágyazott DISSECT-CF IaaS alapmotor (PM/VM ütemezők, erőforrás-megosztás, hálózati csomópontok, tárolók, energiafogyasztás-modellezés, eseménykezelés).
- **`hu.u_szeged.inf.fog.simulator.node`**: Fog/Cloud számítási csomópontok (`ComputingAppliance`, `WorkflowComputingAppliance`, `RenewableWorkflowComputingAppliance`).
- **`hu.u_szeged.inf.fog.simulator.iot` (+ `mobility`, `strategy`)**: IoT eszközök (`Device`, `SmartDevice`, `EdgeDevice`), szenzorok, aktuátorok, mobilitási modellek (Static, RandomWalk, Nomadic, GeoLocation) és eszköz-allokációs stratégiák.
- **`hu.u_szeged.inf.fog.simulator.application` (+ `strategy`)**: IoT alkalmazások, `AppVm` menedzsment és alkalmazásszintű ütemezési/offloading stratégiák (Pliant, PushUp, HoldDown, RuntimeAware stb.).
- **`hu.u_szeged.inf.fog.simulator.fl` (+ `gossip`, `cosim`, `cosim.trackb`, `topology`, `selection`, `merge`, `run`, `demos`)**: Federated Learning keretrendszer — centralizált (`FLOrchestrator`, `FLAggregator`), hierarchikus (`FLHierarchicalSupervisor`) és decentralizált gossip (`FLGossipOrchestrator`, `FLGossipNode`) tanítás; topológia- és linkköltség-modellek (`FLTopology`, `GeoCostModel`, `Lambda2`); peer-választási (`CompositeScore`, `RandomK`, `DegreeBased` stb.) és merge szabályok (`MetropolisHastings`, `DriftSuppressed` stb.); kétirányú / trace-alapú Python ko-szimuláció (`Pass1Main`, `FLRealTrainingConnector`, `FLScenarioRunner`).
- **`hu.u_szeged.inf.fog.simulator.workflow` (+ `aco`, `scheduler`)**: Tudományos és IoT workflow végrehajtás, centralizált/decentralizált hangyakolónia-optimalizálás (ACO) és ütemezők (MaxMin, Renewable, IoT).
- **`hu.u_szeged.inf.fog.simulator.agent` (+ `agentstrategy`, `messagestrategy`, `forecast`, `urbannoise`)**: Ágens-alapú erőforrás-felfedezés és ajánlattétel (`ResourceAgent`, `SwarmAgent`, `SimulatedAnnealing`, Flooding/GuidedSearch).
- **`hu.u_szeged.inf.fog.simulator.energyprovider`**: Megújuló és fosszilis energiaforrások, akkumulátor- és töltésmodellezés (`Solar`, `Battery`, `FossilSource`).
- **`hu.u_szeged.inf.fog.simulator.provider`**: Felhőszolgáltatói árképzés és példánytípusok (`AwsProvider`, `AzureProvider`, `IbmProvider`).
- **`hu.u_szeged.inf.fog.simulator.prediction`**: Idősor-előrejelző alrendszer SQLite alapú adatkezeléssel és külső Python előrejelzők indításával.
- **`hu.u_szeged.inf.fog.simulator.pliant`**: Fuzzy/Pliant döntéstámogató függvények.
- **`hu.u_szeged.inf.fog.simulator.util` (+ `xml`, `tosca`, `result`, `agent`)**: XML/TOSCA parserek, determinisztikus PRNG (`SimRandom`, `SplitMix64`), vizualizálók (`MapVisualiser`, `TimelineVisualiser`, `WorkflowGraphVisualiser`) és eredmény-összesítők.
- **`hu.u_szeged.inf.fog.simulator.demo` (+ `simple`)**: Futtatható példaszimulációk és referenciaforgatókönyvek.

---

## Technológiai stack és verziók

### Kódbázis kora és aktivitása
- **Projekt indulása (`inceptionYear`):** 2016.
- **Utolsó commitok a `master` ágon:**
  - `6fdee6f` — **2026-12-14** (`Add files via upload`)
  - `d83bce2` — **2026-12-07** (`Merge pull request #42 from sed-inf-u-szeged/docs/reproduce-not-preregistered`)
  - `83d9388` — **2026-12-02** (`Merge pull request #40 from sed-inf-u-szeged/fix/flaggregator-merge`)
- A kódbázis aktívan fejlesztett, legutóbbi fő bővítése a gossip FL ko-szimulációs modul és a hozzá tartozó Python harness/elemző keretrendszer.

### 1. Core Simulator (`simulator/pom.xml`)
- **Nyelv és build:** Java 11 (`<maven.compiler.release>11</maven.compiler.release>`), Apache Maven (3.8+ / ajánlott 3.9.x).
- **Függőségek:**
  - `org.eclipse.collections:eclipse-collections` `11.1.0`
  - `org.apache.commons:commons-lang3` `3.8.1`
  - `org.apache.commons:commons-math3` `3.6.1` (gráf-Laplacian / $\lambda_2$ sajátérték-számítás)
  - `org.projectlombok:lombok` `1.18.30`
  - `org.xerial:sqlite-jdbc` `3.49.1.0`
  - `com.fasterxml.jackson.core:jackson-databind` `2.12.3`
  - `org.yaml:snakeyaml` `1.32`
  - `org.dom4j:dom4j` `2.1.3`
  - `javax.xml.bind:jaxb-api` `2.1`, `com.sun.xml.bind:jaxb-impl` `2.3.2`, `com.sun.xml.bind:jaxb-core` `2.3.0`
  - `com.vaadin.external.google:android-json` `0.0.20131108.vaadin1`
  - **Teszt:** `org.junit.jupiter:junit-jupiter-api` `5.9.0`
- **Maven pluginok:** `maven-compiler-plugin` `3.8.1`, `maven-surefire-plugin` `3.1.0`, `maven-javadoc-plugin` `3.5.0`, `maven-assembly-plugin` `3.5.0` (`jar-with-dependencies`), `maven-checkstyle-plugin` `3.2.1`, `maven-resources-plugin` `3.3.0`.
- **Opcionális vizualizációs Python csomagok (`simulator/src/main/resources/script/requirement.txt`):** `folium`, `pydotplus` (+ Graphviz v11 Windows-on).

### 2. FL Learning Harness és Elemzés (`harness/requirements.txt`)
- **Nyelv:** Python 3.12 (CPU-s PyTorch, külső FL keretrendszer nélkül).
- **Függőségek:** `torch==2.12.1`, `torchvision==0.27.1`, `numpy==2.4.3`, `scipy==1.18.0`, `pandas==3.0.3`, `matplotlib==3.10.8`, `pytest==9.1.1`.

### 3. Executor (`executor/pom.xml`)
- **Nyelv és build:** Java 11, Maven.
- **Függőségek:** `dissect-cf-fog` `1.0.0-SNAPSHOT` (lokális JAR), `spring-boot-starter-data-mongodb` `2.5.6`, `lombok` `1.18.26` (`provided`).

### 4. Predictor UI (`predictor-ui/ui/package.json` & `predictor-ui/scripts/requirements.txt`)
- **Desktop / Frontend:** Electron `^25.2.0`, Angular `^16.1.0` (`@angular/cli` `~16.1.3`), TypeScript `~5.1.3`, RxJS `~7.8.0`, `chart.js` `^4.3.0`, `chartjs-plugin-annotation` `^3.0.1`, `sqlite3` `^5.1.7`, `python-shell` `^5.0.0`, Karma/Jasmine tesztek.
- **ML Python szkriptek:** `tensorflow==2.21.0`, `scikit-learn==1.9.1`, `skforecast==0.25.0`, `statsmodels==0.15.0`, `numpy==2.5.3`, `pandas==2.3.3`, `scipy==1.18.1`.

---

## Futtatási környezet és előfeltételek

- **Core szimulátorhoz (kötelező):**
  - **JDK 11+** (ajánlott JDK 11–21) és **Apache Maven 3.8+** (3.9.x javasolt).
- **Gossip FL ko-szimulációhoz és kampányfuttatáshoz:**
  - **Python 3.12** a `harness/requirements.txt` csomagjaival (PyTorch CPU indexről telepítve).
  - POSIX shell (`sh` — Linux/macOS vagy Windows-on Git Bash / WSL) a `tools/run_campaign.sh` használatához.
  - Opcionális környezeti változók: `PY=/path/to/python3.12`, `MVN=/path/to/mvn` (a kampánydriver felülbírálásához).
- **Vizualizációs szkriptekhez (opcionális):**
  - Python 3.8+, `folium`, `pydotplus`, Windows-on **Graphviz** (workflow DAG rajzoláshoz).
- **Executor modulhoz (opcionális):**
  - Futó **MongoDB** példány (`spring.data.mongodb.uri=mongodb://localhost/dissect`, konfigurálható az `executor/src/main/resources/application.properties` fájlban).
- **Predictor UI modulhoz (opcionális):**
  - **Node.js / npm** az Angular + Electron felülethez, valamint külön Python környezet a `predictor-ui/scripts/requirements.txt` csomagokkal (SQLite adatbázissal kommunikál).

---

## Indítás, tesztelés és leállítás

### 0. Előkészítés (Klónozás és ágválasztás)
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout master
```

### 1. Core Simulator (`simulator/`)
- **Fordítás és csomagolás (fat JAR létrehozása):**
  > **Ismert build-probléma (`master` ágon verifikálva):** A nyers `mvn clean package` a `test` fázisban elbukik a `FeatureManagerTest` hibája miatt (270 tesztből 1 `ERROR`), így a JAR csomagolás nem fut le. A csomagoláshoz használható parancsok:

  **Linux (bash/zsh):**
  ```bash
  cd simulator
  # Csak a hibás FeatureManagerTest kizárásával:
  mvn clean package -Dtest='!FeatureManagerTest' -Dcheckstyle.skip=true

  # Tesztek kihagyásával (gyors csomagolás):
  mvn clean package -DskipTests -Dcheckstyle.skip=true
  ```

  **Windows (PowerShell):**
  ```powershell
  cd simulator
  # Csak a hibás FeatureManagerTest kizárásával:
  mvn clean package "-Dtest=!FeatureManagerTest" "-Dcheckstyle.skip=true"

  # Tesztek kihagyásával (gyors csomagolás):
  mvn clean package -DskipTests "-Dcheckstyle.skip=true"
  ```
- **Tesztek futtatása:**
  - **Linux (bash/zsh):**
    ```bash
    cd simulator
    mvn test
    mvn test -Dtest='hu.u_szeged.inf.fog.simulator.fl.**.*Test'
    ```
  - **Windows (PowerShell):**
    ```powershell
    cd simulator
    mvn test
    mvn test "-Dtest=hu.u_szeged.inf.fog.simulator.fl.**.*Test"
    ```
  *(Megjegyzés: 39 tesztosztály / 270 teszt fut le; 267 sikeres, 2 kihagyott, 1 `ERROR` a `prediction` csomag `FeatureManagerTest.getFeaturesWithEnoughData` metódusában `NullPointerException` miatt. A `ParallelUsageTest` és `PowerMeterTest` időzítés-érzékeny `@Timeout` korlátai terhelés alatt időszakosan hibázhatnak.)*
- **Példaszimuláció indítása CLI-ből (Linux és Windows):**
  ```bash
  java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.simple.FogSimulationExample
  ```
  *(A HTML térkép/idővonal vizualizációhoz előzetesen telepítendő: `pip install -r src/main/resources/script/requirement.txt`, Linuxon opcionálisan `sudo apt install graphviz`.)*
- **Javadoc generálása:**
  ```bash
  mvn javadoc:javadoc
  ```
- **Leállítás:** A szimulációk konzolos batch futások, a diszkrét eseménysor kiürülésekor automatikusan terminálnak; futás közben `Ctrl+C` (`SIGINT`) szakítja meg őket.

### 2. FL Ko-szimulációs Kampány és Python Harness
- **Python függőségek telepítése:**
  - **Linux (bash/zsh):**
    ```bash
    python3 -m venv .venv
    source .venv/bin/activate
    pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
    pip install -r harness/requirements.txt
    ```
  - **Windows (PowerShell):**
    ```powershell
    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
    pip install -r harness/requirements.txt
    ```
- **Python egységtesztek futtatása:**
  ```bash
  python -m pytest harness/   # Linuxon: python3 -m pytest harness/
  ```
- **Teljes vagy szakaszos kampány futtatása (Linuxon közvetlenül, Windowson Git Bash / WSL alatt):**
  ```bash
  sh tools/run_campaign.sh          # teljes kampány: prereg, V, S1-S6, report
  sh tools/run_campaign.sh V        # csak kalibrációs cella + fidelity gate
  sh tools/run_campaign.sh S1 S2    # kiválasztott forgatókönyvek
  ```
- **Riport újragenerálása a referencia artefactokból (újraszimulálás nélkül):**
  ```bash
  python analysis/report.py --results-root artefacts --campaign paper --scenario V --scenario S1 --scenario S2 --scenario S3 --scenario S4 --scenario S5
  ```
- **Leállítás:** `Ctrl+C`-vel biztonságosan megszakítható; a `FLScenarioRunner` minden olyan cellát átugrik újraindításkor, amelynek már megvan a `pass3/run_metadata.json` fájlja.

### 3. Executor (`executor/`)
- **Build és indítás:**
  - **Linux (bash/zsh):**
    ```bash
    cd simulator && mvn clean install -DskipTests -Dcheckstyle.skip=true
    cd ../executor && mvn clean package
    java -jar target/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar
    ```
  - **Windows (PowerShell):**
    ```powershell
    cd simulator; mvn clean install -DskipTests "-Dcheckstyle.skip=true"
    cd ..\executor; mvn clean package
    java -jar target/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar
    ```
- **Leállítás:** `Ctrl+C` (`SIGINT` / `SIGTERM`), a Spring Boot konténer tisztán leállítja a MongoDB pollingot és kapcsolatokat.

### 4. Predictor UI (`predictor-ui/ui/`)
- **Build, futtatás és tesztelés (Linux és Windows):**
  ```bash
  cd predictor-ui/ui
  npm install
  npm run electron:build_and_run   # vagy fejlesztéshez: npm start
  npm test
  ```
- **Leállítás:** Az Electron alkalmazás ablakának bezárásával vagy a terminálban `Ctrl+C`-vel.

---

## Javítási és frissítési javaslatok

1. **Elavult és sebezhető függőségek frissítése:**
   - `simulator/pom.xml`: A `jackson-databind` (`2.12.3`), `snakeyaml` (`1.32` — CVE-2022-1471), `commons-lang3` (`3.8.1`), `dom4j` (`2.1.3`) és a 2013-as `android-json` (`0.0.20131108.vaadin1`) erősen elavultak. Az `android-json` kiváltható a már meglévő Jacksonnal, a többi frissítendő aktuális stabil verzióra.
   - `simulator/pom.xml` JAXB vegyes verziók: `jaxb-api:2.1`, `jaxb-core:2.3.0`, `jaxb-impl:2.3.2` — érdemes egységesíteni vagy Jakarta XML Binding 4.x-re migrálni.
   - `executor/pom.xml`: A `spring-boot-starter-data-mongodb` `2.5.6` verziója 2022 óta EOL (támogatás nélküli); Spring Boot 3.x-re frissítés javasolt.
   - `predictor-ui/ui/package.json`: Angular `16.1` és Electron `25.2` elavultak (mindkettő EOL), biztonsági és karbantarthatósági okból frissítésük indokolt.
2. **Java LTS verzióugrás:**
   - A `simulator` és az `executor` jelenleg Java 11-et céloz; Java 17 vagy Java 21 LTS-re váltás jobb teljesítményt, modern nyelvi elemeket és a Spring Boot 3 kompatibilitást is biztosítaná.
3. **Multi-module Maven és CI/CD bevezetése:**
   - Hiányzik a gyökérszintű aggregator/parent `pom.xml`: az `executor` manuális `mvn install:install-file` lépést igényel, és a `lombok` verziója is eltér a két modulban (`1.18.30` vs. `1.18.26`).
   - Nincs `.github/workflows` CI pipeline; célszerű GitHub Actions-ben futtatni a `mvn test` és `pytest harness/` teszteket, valamint a Checkstyle-t (`failOnViolation` jelenleg `false`).
4. **Build-tapasztalatok és ismert teszthiba javítása (`mvn clean package` verifikáció alapján):**
   - **Blokkoló teszthiba:** A `FeatureManagerTest.getFeaturesWithEnoughData` (`simulator/src/test/java/hu/u_szeged/inf/fog/simulator/test/prediction/FeatureManagerTest.java:23`) `java.lang.NullPointerException`-nel elbukik (`PredictionConfigurator.sqLiteManager is null` a `FeatureManager.java:54` soron), miközben a többi 269 teszt (39 tesztosztály) hiba nélkül lefut (267 pass, 2 skipped). Ez megakadályozza, hogy a szabványos `mvn clean package` elkészítse a `target/*.jar` fájlokat — sürgősen javítandó (pl. null-ellenőrzéssel vagy inicializált `SqLiteManager`-rel a tesztben).
   - **Időzítés-érzékeny (flaky) tesztek:** A beágyazott DISSECT-CF `ParallelUsageTest.taskParallelismTest` (100 ms limit) és `PowerMeterTest.simpleConsumptionMonitoring` (400 ms limit) tesztjei terhelés/JIT bemelegedés alatt időszakosan `TimeoutException`-nel elbukhatnak; érdemes lazítani a valós idejű `@Timeout` korlátokat.
   - **Checkstyle figyelmeztetés-áradat:** A `validate` fázisban futó `maven-checkstyle-plugin:3.2.1` **2022 darab `[WARNING]`** üzenetet ír ki a konzolra (hiányzó Javadocok, `*` importok, import-sorrend, behúzási/whitespace hibák, sorhossz > 140, `AbbreviationAsWordInName` / `TypeName` elnevezési sértések). Bár `failOnViolation=false` miatt nem töri el a buildet, elnyomja a valódi hibaüzeneteket. Érdemes a `checkstyle_rules.xml` szabálykészletet a kódbázishoz igazítani (vagy a kódot formázni).
5. **Python környezetek szétválasztása / összehangolása:**
   - A `harness/requirements.txt` (`numpy==2.4.3`, `pandas==3.0.3`, `scipy==1.18.0`) és a `predictor-ui/scripts/requirements.txt` (`numpy==2.5.3`, `pandas==2.3.3`, `scipy==1.18.1`) egymással ütköző verziókat rögzít; érdemes `pyproject.toml`-lal vagy dokumentált külön `venv`-ekkel kezelni őket.
6. **Repó-méret és hordozhatóság:**
   - Az `artefacts/` mappa nagyszámú generált CSV/JSON/PNG és `.xlsx` fájlt tárol közvetlenül Gitben, ami növeli a repó méretét (Git LFS vagy külső release/Zenodo tárhely célszerűbb).
   - A `tools/run_campaign.sh` POSIX shellre támaszkodik és fix `tools/apache-maven-3.9.16` fallback útvonalat keres; Maven Wrapper (`mvnw`) és cross-platform Python driver egyszerűsítené a Windows-os futtatást.
   - A `simulator/README.md` egy nem létező `IoTSimulation` osztályra hivatkozik a CLI példában (a tényleges osztály `IoTSimulationExample` vagy `XMLSimulation`).

---

## Kulcsfontosságú fájlok és belépési pontok

### Dokumentáció és konfiguráció
- `README.md` — Projekt fő leírása és moduláttekintés.
- `REPRODUCE.md` — Gossip FL eredmények reprodukciós útmutatója.
- `simulator/pom.xml` — Core szimulátor Maven build, függőségek, assembly és checkstyle konfiguráció.
- `executor/pom.xml` & `executor/src/main/resources/application.properties` — Spring Boot executor build és MongoDB konfiguráció.
- `harness/requirements.txt` & `harness/pytest.ini` — PyTorch harness függőségek és pytest konfiguráció.
- `predictor-ui/ui/package.json` & `predictor-ui/scripts/requirements.txt` — Electron/Angular és Python ML előrejelző konfigurációk.
- `scenarios/V.yaml`, `scenarios/S1.yaml`–`scenarios/S6.yaml`, `scenarios/S1_smoke.yaml` — FL kísérleti forgatókönyvek.
- `tools/run_campaign.sh` — Gated FL kampányfuttató szkript.

### Belépési pontok (`main` / CLI)
- **FL forgatókönyv-futtató:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/run/FLScenarioRunner.java`
- **FL Pass-1 trace generátor:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/cosim/Pass1Main.java`
- **FL Python harness belépési pont:** `harness/run.py` és `harness/trackb_worker.py` (valamint `harness/fidelity_check.py`)
- **Elemző / riport generátor:** `analysis/report.py`, `analysis/campaign.py`
- **Általános szimulátor demók:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/` (`XMLSimulation.java`, `WorkflowSimulation.java`, `IoTWorkflowSimulation.java`, `RenewableWorkflowSimulation.java`, `PredictionSimulation.java`, `AgentTestUNC.java`, valamint `simple/*Example.java` és `fl/demos/FL*Demo.java`)
- **Executor alkalmazás:** `executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/ExecutorApplication.java`
- **Predictor UI Python belépési pont:** `predictor-ui/scripts/main.py`

### Központi magosztályok
- **Felhő/Fog csomópont és IoT alapok:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/node/ComputingAppliance.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/iot/Device.java` (`SmartDevice.java`, `EdgeDevice.java`)
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/application/Application.java`
- **Federated Learning és Gossip ko-szimuláció:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLOrchestrator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLAggregator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLHierarchicalSupervisor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/gossip/FLGossipOrchestrator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/gossip/FLGossipNode.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/topology/FLTopology.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/cosim/trackb/FLRealTrainingConnector.java`
- **Workflow és Ágens modulok:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/WorkflowExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
- **DISSECT-CF alaposztályok:** `simulator/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/Timed.java` és `iaas/IaaSService.java`
