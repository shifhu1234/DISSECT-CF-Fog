# Ág: `aco-cbba-mab-apps-refactor`

> **Állapot-összefoglaló:** Az `aco-cbba-mab-apps-refactor` (remote referencia: `origin/aco-cbba-mab-apps-refactor`, utolsó commit: `65a5a9e`) egy **Java 17-re frissített, erősen átalakított és ágens-központúra szűkített fejlesztői ág**. A `refactor` ágvonal új alkalmazásmodelljére és csomagstruktúrájára építve integrálja az alkalmazás-szintű **ACO** (Ant Colony Optimization), a szinkron/aszinkron **CBBA** (Consensus-Based Bundle Algorithm) és a **MAB** (Multi-Armed Bandit) megerősítéses tanulási (RL) döntéshozatali algoritmusokat, miközben a nem-ágens szimulátormodulok többségét (170 fájl) törölte.

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok:**
  - Merge-base a `master`-rel: `818da78` (**2026-01-05**, `Merge pull request #33 from sed-inf-u-szeged/feature-guided-branch2`).
  - Saját commitok (`master..origin/aco-cbba-mab-apps-refactor`, 22 db):
    - `28cad53` — **2026-02-18** (`java 17 update, new app model and structure`)
    - `c87a6f3` — **2026-02-27** (`Improve thermal-aware scaling policy`)
    - `81fc535` / `365b361` — **2026-03-05** (`Refine predictive scaling algorithm`)
    - `18bfcb9` / `6d88641` / `bae96a2` / `31c5d3c` / `7e4dc9b` — **2026-03-20..26** (skálázási refaktor, batch scale-up, `ScalableGreedySwarmAgent`, ICE26 orkesztrációs algoritmusok)
    - `39d3526` — **2026-04-02** (`added DT main for testing`)
    - `65a5a9e` — **2026-05-22** (`Integrated ACO, CBBA, MAB for applications for the refactor branch`, +3548 / -343 sor, 35 fájl)
  - A `master` legfrissebb állapotához (`6fdee6f`, 2026-12-14) képest ~7 hónappal le van maradva.
- **Mivel tud többet a `master`-nél?**
  - **MAB (Multi-Armed Bandit) megerősítéses tanulási réteg (`rl/` + `MABLearningDecisionMaker`):** Új `hu.u_szeged.inf.fog.simulator.rl` csomag (`MABTable`, `State`, `StateType`) és `MABLearningDecisionMaker`, amely feladatszám-csoportok (`State`) alapján jutalomtáblával és mintavételi számlálóval (`pulls`) dinamikusan választ a szinkron és aszinkron CBBA döntéshozók között.
  - **Alkalmazás-szintű ACO optimalizálás (`aco/`):** A korábbi `workflow/aco` csomagot általánosítva bevezeti a centralizált (`CentralisedAnt`, `CentralisedAntOptimiserApplication`) és decentralizált (`DecentralisedAntApplication`, `DecentralisedAntOptimiserApplication`, `ClusterMessengerApplication`) alkalmazás-allokációs hangyakolónia-optimalizálást és a `ClusterSorter` rangsorolót.
  - **Szinkron és aszinkron CBBA döntéshozatal (`agent/decision/` + `CBBAResourceAgent`):** Teljes konszenzusalapú csomag-allokációs implementáció (`CBBABasedDecisionMaker`, `CBBAExecutor`, `AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`, `CBBAMessenger`, `CBBAResourceAgent`).
  - **Átdolgozott, absztrakt `ResourceAgent` és `DecisionMaker` architektúra:** A `ResourceAgent` absztrakt alaposztály lett (`StandardResourceAgent`, `CBBAResourceAgent` leszármazottakkal), az ajánlatgenerálás és döntéshozatal pedig a `DecisionMaker` hierarchiába került (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`, `MABLearningDecisionMaker`).
  - **Új alkalmazásmodell, skálázási ügynökök és Java 17-es DISSECT-CF alapmotor (`refactor` ágvonal):**
    - A beágyazott DISSECT-CF mag (`hu.mta.sztaki.lpds.cloud.simulator.*`) Java 17-re frissítve (23 magfájl + 13 tesztfájl frissítve, új `RandomSchedulerTest`).
    - Átszervezett ágenscsomagok: `agent/management/` (`SwarmAgent`, `ForecastBasedSwarmAgent`, `GreedyNoiseSwarmAgent`, `ScalableGreedySwarmAgent` — prediktív, hőmérséklet-tudatos és nagy léptékű batch scale-up skálázással), `agent/application/{dummy,noise}/`, `agent/strategy/{mapping,message}/`, `agent/util/`, `common/{node,util}/`.
    - 6 futtatható ágens-demó (`BroadcastAndAntsDemo`, `CBBADemo`, `RLearningDemo`, `NoiseClassDemo`, `DummyAppDemo`, `DigitalTwinDemo`), JSON példa-konfigurációk (`App-1921.json.example`, `UNC.json.example`, `dt-input.json.example`), Python generátor (`unc-gen.py`), valamint 2 új ágens JUnit teszt (`FirstFitTest`, `ResourceAgentCapacityValidationTest`).
- **Mivel tud kevesebbet a `master`-nél?**
  - **170 meglévő szimulátorfájl törölve:** A `28cad53` refaktor eltávolította szinte az összes nem-ágens modult a `simulator/` alól:
    - Teljes `fl/` (Federated Learning) modul és demók (`LPDS_FL_*.xml`),
    - Teljes `workflow/` modul (a kiemelt `aco/` osztályok kivételével) és `WORKFLOW_examples/`,
    - Teljes `prediction/` modul és `FeatureManagerTest`,
    - Teljes `iot/`, `application/`, `energyprovider/`, `provider/`, `pliant/`, `util/xml/`, `util/tosca/`, `util/result/`, a régi `demo/*` és `demo/simple/*` osztályok, a `TOSCA_examples/` és a vizualizációs Python szkriptek (`DAG.py`, `map.py`, `clusterMap.py`, `requirement.txt`).
  - **Hiányoznak a `master` 2026. január utáni fejlesztései:** A teljes decentralizált Gossip és hierarchikus FL ko-szimulációs keretrendszer (`fl/gossip/*`, `fl/cosim/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), a `commons-math3:3.6.1`, a `prediction` cross-platform javításai és az OpenStreetMap tile-javítás.

---

## Technológiai és verzióeltérések

- **`simulator/pom.xml`:**
  - **Java verzió emelése:** `<maven.compiler.release>` **11 → 17** (JDK 17+ szükséges a fordításhoz és futtatáshoz).
  - **Frissített függőségek:**
    - `org.junit.jupiter:junit-jupiter-api` `5.9.0` → `5.9.3`
    - `org.apache.commons:commons-lang3` `3.8.1` → `3.12.0`
    - `org.eclipse.collections:eclipse-collections` `11.1.0` → `12.0.0.M1` (+ külön `eclipse-collections-api` `12.0.0.M1`)
  - **Új függőségek:**
    - `it.unimi.dsi:dsiutils` `2.7.3`
    - `org.apache.commons:commons-collections4` `4.2`
  - **Hiányzó függőség a `master`-hez képest:** `org.apache.commons:commons-math3:3.6.1` (a Gossip FL modul miatt csak a `master`-en szerepel).
  - **Maven pluginok:** Változatlan verziók (`maven-compiler-plugin` `3.8.1`, `maven-surefire-plugin` `3.1.0`, `maven-assembly-plugin` `3.5.0`, `maven-checkstyle-plugin` `3.2.1`), `simulator/src/main/resources/checkstyle/checkstyle-suppressions.xml` frissítve.
- **Egyéb modulok (`executor/`, `predictor-ui/`, `harness/`):**
  - Az `executor/pom.xml` változatlanul Java 11-et céloz, de a törölt `util/result/*` és `demo/XMLSimulation` osztályok miatt **nem kompatibilis** ezzel a szimulátor-ágon készült JAR-ral.
  - A `harness/` (Python 3.12 / PyTorch) nem létezik ezen az ágon.
- **Hatás a `master` ismert build/teszt hibáira:**
  - **`FeatureManagerTest` NPE:** Az ágon **nem jelentkezik**, mert a teljes `prediction/` modul és maga a `FeatureManagerTest.java` is törölve lett.
  - **`ParallelUsageTest` és `PowerMeterTest` (flaky timeout):** Mindkét tesztosztály frissítve lett a Java 17-es DISSECT-CF frissítéssel, de a valós idejű időkorlátok terhelés alatt továbbra is érzékenyek lehetnek.
  - **Checkstyle warningok:** `failOnViolation=false` változatlan, de a 170 törölt fájl miatt jóval kevesebb forrásfájlt érint.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

**Előfeltétel:** Telepített **JDK 17+** és **Apache Maven 3.8+**.

### Klónozás és ág lekérése

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-cbba-mab-apps-refactor
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-cbba-mab-apps-refactor
```

### Build, tesztelés és az ág demóinak indítása

**Linux (bash/zsh):**
```bash
cd simulator
mvn clean package -Dcheckstyle.skip=true
mvn test -Dtest='hu.u_szeged.inf.fog.simulator.agent.**.*Test'
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.BroadcastAndAntsDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.CBBADemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.RLearningDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.NoiseClassDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.DummyAppDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.DigitalTwinDemo
```

**Windows (PowerShell):**
```powershell
cd simulator
mvn clean package "-Dcheckstyle.skip=true"
mvn test "-Dtest=hu.u_szeged.inf.fog.simulator.agent.**.*Test"
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.BroadcastAndAntsDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.CBBADemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.RLearningDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.NoiseClassDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.DummyAppDemo
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.agent.demo.DigitalTwinDemo
```

### Leállítás

- A fenti demók konzolos, diszkrét eseményvezérelt batch futások: az eseménysor kiürülésekor automatikusan terminálnak.
- Futás közbeni megszakítás Linuxon és Windowson egyaránt: `Ctrl+C` (`SIGINT`).

---

## Érintett és új fájlok ezen az ágon

Összesen **51 új**, **48 módosított**, **11 átnevezett/átmozgatott** és **170 törölt** fájl a `master` ághoz képest (mind a `simulator/` modulon belül).

### Módosított, átmozgatott és törölt meglévő fájlok

- **Build és konfiguráció (3 db):**
  - `simulator/.gitignore`
  - `simulator/pom.xml`
  - `simulator/src/main/resources/checkstyle/checkstyle-suppressions.xml`
- **DISSECT-CF IaaS alapmotor (23 db módosított fájl a `simulator/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/` alatt):**
  - `DeferredEvent.java`, `energy/AggregatedEnergyMeter.java`, `energy/EnergyMeter.java`, `energy/powermodelling/LinearConsumptionModel.java`, `energy/powermodelling/PowerState.java`, `energy/specialized/IaaSEnergyMeter.java`, `energy/specialized/PhysicalMachineEnergyMeter.java`, `iaas/IaaSService.java`, `iaas/PhysicalMachine.java`, `iaas/VMManager.java`, `iaas/VirtualMachine.java`, `iaas/pmscheduling/CapacityChangeManager.java`, `iaas/pmscheduling/MultiPMController.java`, `iaas/resourcemodel/FreqSyncer.java`, `iaas/vmscheduling/SmallestFirstScheduler.java`, `iaas/vmscheduling/pmiterators/RandomIterator.java`, `io/NetworkNode.java`, `io/Repository.java`, `io/StorageObject.java`, `notifications/LoopedDispatcher.java`, `util/CloudLoader.java`, `util/PowerTransitionGenerator.java`, `util/SeedSyncer.java`
- **Ágens magosztályok (9 db módosított fájl a `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/` alatt):**
  - `AgentApplication.java`, `Capacity.java`, `Deployment.java`, `MessageHandler.java`, `Offer.java`, `ResourceAgent.java`, `Submission.java`, `forecast/ForecasterManager.java`, `forecast/ForecasterWorker.java`
- **Módosított DISSECT-CF tesztek (13 db a `simulator/src/test/java/at/ac/uibk/dps/cloud/simulator/test/` alatt):**
  - `IaaSRelatedFoundation.java`, `complex/ParallelUsageTest.java`, `simple/DeferredEventTest.java`, `simple/StateDependentTest.java`, `simple/cloud/IaaSServiceTest.java`, `simple/cloud/PowerMeterTest.java`, `simple/cloud/RepositoryTest.java`, `simple/cloud/ResourceConsumptionTest.java`, `simple/cloud/ResourceSpreadingTest.java`, `simple/cloud/VMTest.java`, `simple/cloud/pmscheduler/AlwaysOnMachinesTest.java`, `simple/cloud/pmscheduler/SchedulerDependentTest.java`, `simple/cloud/vmscheduler/RoundRobinTest.java`
- **Átnevezett / átmozgatott fájlok (11 db):**
  - `workflow/aco/CentralisedAnt.java` → `aco/CentralisedAnt.java`
  - `workflow/aco/CentralisedAntOptimiser.java` → `aco/CentralisedAntOptimiserApplication.java`
  - `workflow/aco/DecentralisedAnt.java` → `aco/DecentralisedAntApplication.java`
  - `workflow/aco/DecentralisedAntOptimiser.java` → `aco/DecentralisedAntOptimiserApplication.java`
  - `agent/agentstrategy/AgentStrategy.java` → `agent/strategy/mapping/MappingStrategy.java`
  - `agent/agentstrategy/SimulatedAnnealing.java` → `agent/strategy/mapping/SimulatedAnnealingStrategy.java`
  - `agent/messagestrategy/FloodingMessagingStrategy.java` → `agent/strategy/message/FloodingMessagingStrategy.java`
  - `agent/messagestrategy/GuidedSearchMessagingStrategy.java` → `agent/strategy/message/GuidedSearchMessagingStrategy.java`
  - `agent/messagestrategy/MessagingStrategy.java` → `agent/strategy/message/MessagingStrategy.java`
  - `util/agent/AgentOfferWriter.java` → `agent/util/AgentOfferWriter.java`
  - `src/test/java/.../test/random/SimRandomTest.java` → `src/test/java/.../random/SimRandomTest.java`
- **Törölt csomagok és fájlok összefoglalva (170 db):**
  - Teljes `application/`, `demo/` (beleértve `demo/simple/`), `energyprovider/`, `fl/`, `iot/`, `node/`, `pliant/`, `prediction/`, `provider/`, `util/` (a `util/xml/`, `util/tosca/`, `util/result/` csomagokkal együtt), `workflow/` (a 4 áthelyezett ACO fájl kivételével), a régi `agent/SwarmAgent.java`, `agent/agentstrategy/{DirectMapping,FirstFit}AgentStrategy.java`, `agent/urbannoise/*`, `test/prediction/FeatureManagerTest.java`, valamint `resources/demo/{LPDS_FL_*.xml, TOSCA_examples/*, WORKFLOW_examples/*, AGENT_examples/app_input.json.example}` és `resources/script/{DAG.py, clusterMap.py, map.py, requirement.txt}`.

### Újonnan létrehozott fájlok (51 db)

- **Alkalmazás-szintű ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
- **MAB / Reinforcement Learning (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/MABTable.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/State.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/StateType.java`
- **Specializált ágensek, döntéshozók és stratégiák (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/StandardResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/BroadcastBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBAMessenger.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/MABLearningDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/management/ForecastBasedSwarmAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/management/GreedyNoiseSwarmAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/management/ScalableGreedySwarmAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/management/SwarmAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/mapping/DirectMappingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/mapping/FirstFitMappingStrategy.java`
- **Alkalmazásmodellek, demók és segédosztályok (`agent/application/`, `agent/demo/`, `agent/util/`, `common/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/application/dummy/DummyServer.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/application/noise/NoiseSensor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/application/noise/RemoteServer.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/application/noise/Sun.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/BroadcastAndAntsDemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/CBBADemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/Config.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/DigitalTwinDemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/DummyAppDemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/NoiseClassDemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/demo/RLearningDemo.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/util/AgentApplicationReader.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/util/AppDescriptionGenerator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/util/NoiseAppCsvExporter.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/node/ComputingAppliance.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/CsvVisualiser.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/EnergyDataCollector.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/GeoLocation.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/RepoFileManager.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/ScenarioBase.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/common/util/SimLogger.java`
- **Erőforrások, szkriptek és új tesztek:**
  - `simulator/src/main/resources/demo/AGENT_examples/App-1921.json.example`
  - `simulator/src/main/resources/demo/AGENT_examples/UNC.json.example`
  - `simulator/src/main/resources/demo/AGENT_examples/dt-input.json.example`
  - `simulator/src/main/resources/script/agent/unc-gen.py`
  - `simulator/src/test/java/at/ac/uibk/dps/cloud/simulator/test/simple/cloud/vmscheduler/RandomSchedulerTest.java`
  - `simulator/src/test/java/hu/u_szeged/inf/fog/simulator/agent/FirstFitTest.java`
  - `simulator/src/test/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgentCapacityValidationTest.java`

---

## Összefüggések és átfedések más ágakkal

- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - **Közvetlen funkcionális és kód-szintű átfedés:** Az `aco-cbba-mab-apps-refactor` az `aco-for-applications` továbbfejlesztett és a `refactor` ágvonalra portolt változata. Közös bennük az alkalmazás-szintű ACO (`aco/*Application`, `ClusterSorter`), a szinkron/aszinkron CBBA (`CBBAResourceAgent`, `CBBAExecutor`, `AsyncCBBAExecutor`), a `StandardResourceAgent` és a `DecisionMaker` réteg.
  - **Fő különbségek:** Ez az ág hozzáadja a **MAB megerősítéses tanulást** (`rl/*`, `MABLearningDecisionMaker`, `RLearningDemo`), nem tartalmazza a `GuidedResourceAgent`/`GuidedMessageHandler` osztályokat (a guided search a `agent/strategy/message/` alá van szervezve), és a törölt `workflow/` miatt nem tartja meg a `*Workflow` ACO osztályokat.
- **`master` (`master_REPO_MAP_hu.md`):**
  - Súlyos szerkezeti eltérés: míg a `master` megőrizte az összes modult és kiegészült a Gossip FL keretrendszerrel, ez az ág Java 17-re váltott, átszervezte az ágens/közös csomagokat és törölte az összes nem-ágens szimulátormodult.
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - Nincs funkcionális átfedés, de szerkezetileg és API-szinten összeférhetetlen (`webadmin-refactor` a `simulator/` modult a gyökérbe mozgatta és a `SimulatorJobResult`-ot bővíti, amely itt törölve van).
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`) és `gh-pages` (`gh-pages_REPO_MAP_hu.md`):**
  - Nincs funkcionális átfedés (`FL-Module` már beolvasztott történeti ág, a `fl/` itt teljesen törölve van; `gh-pages` árva dokumentációs ág).
- **Kapcsolódó, még nem térképezett remote ágak:**
  - `origin/refactor` (`965da5d`): ugyanarra a `28cad53`..`39d3526` refaktor-ágvonalra épül, amelyre ennek az ágnak a `65a5a9e` commitja ráült.
  - `origin/aco-cbba-mab-apps` (`6684538`): valószínűleg ugyanennek az ACO + CBBA + MAB integrációnak a nem-refaktorált (`master`-közelibb) párja.

---

## Redundáns adatok és kódduplikációk

- **Jelentős demó-kódduplikáció (`agent/demo/`):**
  - A `BroadcastAndAntsDemo.java` (222 sor), `CBBADemo.java` (384 sor), `RLearningDemo.java` (218 sor), `NoiseClassDemo.java` (350 sor) és `DummyAppDemo.java` (147 sor) a közös `Config.java` ellenére is nagy mennyiségű ismétlődő szimuláció- és topológia-inicializáló kódot tartalmaz.
- **CBBA szinkron/aszinkron duplikáció:**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` és `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` jelentős átfedő csomagépítési, licitálási és üzenetkezelési logikát ismétel meg közös alaposztály nélkül.
- **Erős csatolás a `DecisionMaker` alaposztályban:**
  - A `DecisionMaker` közvetlen publikus `CBBAResourceAgent CBBASender` és `StandardResourceAgent standardSender` mezőket tart fent (ugyanaz az architekturális adósság, mint az `aco-for-applications` ágon), ami megtöri a polimorfizmust.
- **Feleslegessé vált függőségek a `simulator/pom.xml`-ben:**
  - A `prediction/`, `util/xml/`, `util/tosca/` és `workflow/` modulok törlése után is bennmaradtak a `sqlite-jdbc`, `jaxb-api`/`jaxb-impl`/`jaxb-core`, `dom4j`, `snakeyaml` és `android-json` függőségek, továbbá `eclipse-collections` esetén egy nem végleges milestone verzió (`12.0.0.M1`) került be.

---

## Várható merge-ütközések (konfliktusok)

A `git merge-tree --write-tree master origin/aco-cbba-mab-apps-refactor` ellenőrzés alapján a közvetlen merge **22 darab közvetlen Git `modify/delete` ütközést** okoz (mind olyan fájl, amelyet ez az ág a `28cad53` refaktor során törölt, a `master` viszont azóta módosított):

- **Federated Learning modul (14 fájl):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/{EvaluationEvent,FLAggregator,FLEdgeDevice,FLOrchestrator,GlobalModelBroadcastEvent,RoundTimeoutEvent}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/demos/{FLHolographicUseCase_S0..S4,FLSimulationExample}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/util/EnergyDataCollectorFL.java`
  - `simulator/src/main/resources/demo/LPDS_FL_Holographic.xml`
- **Prediction modul (6 fájl):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/{PredictionSimulation,PredictionSimulationDefinition}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/prediction/FeatureManager.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/prediction/communication/launchers/{ElectronLauncher,Launcher,PredictorLauncher}.java`
- **Segédosztályok és szkriptek (2 fájl):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/util/SimRandom.java`
  - `simulator/src/main/resources/script/map.py`
- **Súlyos szemantikai és fordítási ütközések:**
  - A `ComputingAppliance` (`node/` → `common/node/`), `SimLogger`/`ScenarioBase`/`GeoLocation`/`EnergyDataCollector` (`util/`/`iot/mobility/` → `common/util/`) és `workflow/aco/` → `aco/` csomagátmozgatások, a `ResourceAgent` absztrakttá tétele, valamint a DISSECT-CF Java 17-es API-változásai **eltörik a `master` összes megmaradó modulját** (`fl/`, `workflow/`, `iot/`, `application/`, `prediction/`, `executor/`).

---

## Integrációs / Merge terv

1. **Ne történjen közvetlen `git merge` a `master` ágba:** A 170 törölt fájl és a 22 `modify/delete` konfliktus megsemmisítené a `master` FL, IoT, Workflow, Prediction és Executor funkcionalitását. Az integrációt **két független, szelektív lépésre** érdemes bontani (és érdemes előbb összevetni a párhuzamos `origin/aco-cbba-mab-apps` és `origin/refactor` ágakkal is).
2. **1. fázis — Az egyedi algoritmusok (`65a5a9e`) szelektív átemelése:**
   - Az `aco/`, `rl/`, `agent/decision/`, `CBBAResourceAgent`, `StandardResourceAgent` és az új demók/tesztek átültetése (vagy a `master` jelenlegi csomagszerkezetére, vagy — ha a `refactor` ágvonalat önálló jövőbeli v2-ként fogadják el — közvetlenül az `origin/refactor` ágra).
   - A `workflow/aco/` osztályok megőrzése (ne törlődjenek a workflow szimulációk), miközben a közös feromon-/hangyalogika közös absztrakt ősosztályba kerül.
3. **2. fázis — A Java 17 + DISSECT-CF alapmotor frissítésének külön PR-ként kezelése:**
   - A `hu.mta.sztaki.lpds.cloud.simulator.*` frissítés és a `<maven.compiler.release>17</maven.compiler.release>` váltás csak akkor olvasztható be a `master`-be, ha a `fl/`, `workflow/`, `iot/`, `prediction/` és `executor/` modulokat is hozzáigazítják, és a `12.0.0.M1` milestone `eclipse-collections` verziót stabil kiadásra cserélik, megtartva a `master` `commons-math3:3.6.1` függőségét.
4. **Duplikációk és architekturális adósság felszámolása merge előtt:**
   - A `DecisionMaker` publikus `CBBASender` / `standardSender` mezőinek refaktorálása típusbiztos generikus (`DecisionMaker<T extends ResourceAgent>`) vagy közös `ResourceAgent` referenciára.
   - A `CBBAExecutor` / `AsyncCBBAExecutor` és `CBBABasedDecisionMaker` / `AsyncCBBABasedDecisionMaker` közös logikájának kiemelése absztrakt ősosztályba.
   - Az `agent/demo/*Demo.java` osztályok közös topológia- és szimuláció-felépítésének összevonása egy paraméterezhető futtatóba.
5. **Ellenőrzés:**
   - A `FirstFitTest`, `ResourceAgentCapacityValidationTest` és `RandomSchedulerTest` mellett minimálisan 1-1 smoke JUnit teszt hozzáadása az ACO, CBBA és MAB (`MABLearningDecisionMaker` / `MABTable`) folyamatokra, majd teljes `mvn test` futtatás minden megtartott modulra.
