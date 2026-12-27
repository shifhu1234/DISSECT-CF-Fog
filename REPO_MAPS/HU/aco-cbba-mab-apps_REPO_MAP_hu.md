# Ág: `aco-cbba-mab-apps`

> **Állapot-összefoglaló:** Az `aco-cbba-mab-apps` (remote referencia: `origin/aco-cbba-mab-apps`, utolsó commit: `6684538`) egy **Java 11-es, `master`-kompatibilis funkcióág**, amely a `master` összes meglévő modulját (FL, Workflow, IoT, Prediction, Executor) megőrizve integrálja az alkalmazás-szintű **ACO** (Ant Colony Optimization), a szinkron/aszinkron **CBBA** (Consensus-Based Bundle Algorithm) és a **MAB** (Multi-Armed Bandit) megerősítéses tanulási (RL) döntéshozatali algoritmusokat, valamint külön osztályokba szervezi a Guided Search ügynököt (`GuidedResourceAgent`, `GuidedMessageHandler`). A `master` ággal **0 közvetlen Git merge-ütközése** van.

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok:**
  - Merge-base a `master`-rel: `7fe1d3d` (**2026-03-02**, `Delete .github/workflows directory`).
  - Saját commitok (`master..origin/aco-cbba-mab-apps`, 2 db):
    - `6b7c607` — **2026-05-22** (`Integrated ACO, CBBA, MAB for applications, separated Guided thing to their own classes`)
    - `6684538` — **2026-05-22** (`Fixed Guided thing demo and added missing functions to RA classes`)
  - A `master` legfrissebb állapotához (`6fdee6f`, 2026-12-14) képest ~7 hónappal le van maradva.
- **Mivel tud többet a `master`-nél?**
  - **MAB (Multi-Armed Bandit) megerősítéses tanulási réteg (`rl/` + `MABLearningDecisionMaker`):** Új `hu.u_szeged.inf.fog.simulator.rl` csomag (`MABTable`, `State`, `StateType`) és `MABLearningDecisionMaker`, amely a komponensszám alapján feladatszám-csoportokba (`State`: `< 20` vs. `>= 20`) sorolja az alkalmazásokat, majd jutalomtáblával (normalizált telepítési idő és üzenetszám súlyozott jutalma) és mintavételi számlálóval (`pulls`) dinamikusan választ a szinkron és aszinkron CBBA döntéshozók között.
  - **Alkalmazás-szintű ACO optimalizálás (`aco/`):** A korábbi `workflow/aco` csomagot kiemeli a `hu.u_szeged.inf.fog.simulator.aco` csomagba (megtartva a `*Workflow` osztályokat a meglévő workflow demókhoz), és hozzáadja az alkalmazás-orientált centralizált (`CentralisedAntOptimiserApplication`) és decentralizált (`DecentralisedAntApplication`, `DecentralisedAntOptimiserApplication`, `ClusterMessengerApplication`) hangyakolónia-optimalizálókat, valamint a `ClusterSorter` rangsorolót.
  - **Szinkron és aszinkron CBBA döntéshozatal (`agent/decision/` + `CBBAResourceAgent`):** Teljes konszenzusalapú csomag-allokációs implementáció (`CBBABasedDecisionMaker`, `CBBAExecutor`, `AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`, `CBBAMessenger`, `CBBAResourceAgent`).
  - **Absztrakt `ResourceAgent` hierarchia és `DecisionMaker` réteg:** A `ResourceAgent` absztrakt alaposztály lett három specializált leszármazottal (`StandardResourceAgent`, `CBBAResourceAgent`, `GuidedResourceAgent` + `GuidedMessageHandler`), az ajánlatgenerálás és döntéshozatal pedig a `DecisionMaker` hierarchiába került (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`, `MABLearningDecisionMaker`). A `6684538` commit javította a `AgentTestUNC.java` demót is (`GuidedResourceAgent` példányosítással).
  - **Új futtatható demók és apróbb bővítések:** 3 új futtatható ágens-demó (`ACOsTests`, `CBBAAgentTest`, `RLearningTest`), `AgentApplicationReader.appCount` számláló, `NoiseSensor` leállási (`shutDown`) flag és `SwarmAgent`/`Capacity`/`Deployment`/`Submission` bővítések.
- **Mivel tud kevesebbet a `master`-nél?**
  - **Hiányoznak a `master` 2026. március 2. utáni fejlesztései:** A teljes decentralizált Gossip és hierarchikus Federated Learning ko-szimulációs keretrendszer (`fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/run/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), a `commons-math3:3.6.1` függőség, a `prediction` modul 2026-os cross-platform javításai (`edc5224`) és az OpenStreetMap tile-szolgáltató javítása (PR #39).
  - **Nincsenek új egységtesztek:** Az ág 0 új JUnit tesztosztályt ad hozzá az ACO/CBBA/MAB/DecisionMaker funkciókhoz.

---

## Technológiai és verzióeltérések

- **`simulator/pom.xml`:**
  - Az ág **nem módosította** a `simulator/pom.xml` fájlt (marad **Java 11** és ugyanaz a Maven plugin-készlet).
  - A `master` jelenlegi állapotához képest a `7fe1d3d` merge-base miatt két függőségi eltérés látszik: ezen az ágon még szerepel az `org.apache.commons:commons-collections4:4.2` (amelyet az ág új kódja nem használ, a `master` pedig később eltávolított), viszont hiányzik belőle az `org.apache.commons:commons-math3:3.6.1` (amelyet később a Gossip FL adott hozzá a `master`-en).
- **`executor/pom.xml`:** Teljes mértékben megegyezik a `master` ággal (Java 11, Spring Boot MongoDB `2.5.6`).
- **`predictor-ui/` és `harness/`:** A `harness/` (Python 3.12 / PyTorch) nem létezik ezen az ágon; a `predictor-ui/scripts/requirements.txt` régebbi Python csomagverziókat rögzít, mint a `master`.
- **Hatás a `master` ismert build/teszt hibáira:**
  - A `FeatureManagerTest` `NullPointerException` hibát (`PredictionConfigurator.sqLiteManager is null`), a 2022 körüli Checkstyle figyelmeztetést és a két időzítés-érzékeny DISSECT-CF timeout tesztet (`ParallelUsageTest`, `PowerMeterTest`) ez az ág **nem érinti és nem javítja**.
  - A korábbi `aco-for-applications` ággal ellentétben ezen az ágon az `AgentTestUNC.java` már `GuidedResourceAgent`-et példányosít, így az absztrakt `ResourceAgent` miatti fordítási hiba itt javítva van.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

**Előfeltétel:** Telepített **JDK 11+** és **Apache Maven 3.8+**.

> **Megjegyzés a futtatáshoz:** A `ACOsTests.java`, `CBBAAgentTest.java` és `RLearningTest.java` fájlokban beégetett lokális fejlesztői útvonal szerepel (`StandardResourceAgent.rankingScriptDir = "C:\\Users\\schwa\\Szakdolgozat\\swarm-deployment-main\\for_simulator"`), az `AgentTestUNC.java`-ban pedig `ForecasterManager.predictorScriptDir = "/home/markusa/..."`. Ha külső rangsoroló vagy előrejelző szkripttel futtatod őket, ezeket az útvonalakat előbb a saját környezetedhez kell igazítani.

### Klónozás és ág lekérése

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-cbba-mab-apps
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-cbba-mab-apps
```

### Build, tesztelés és az ág demóinak indítása

**Linux (bash/zsh):**
```bash
cd simulator
mvn clean package -Dtest='!FeatureManagerTest' -Dcheckstyle.skip=true
mvn test -Dtest='!FeatureManagerTest'
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.ACOsTests
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.CBBAAgentTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.RLearningTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.AgentTestUNC
```

**Windows (PowerShell):**
```powershell
cd simulator
mvn clean package "-Dtest=!FeatureManagerTest" "-Dcheckstyle.skip=true"
mvn test "-Dtest=!FeatureManagerTest"
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.ACOsTests
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.CBBAAgentTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.RLearningTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.AgentTestUNC
```

### Leállítás

- A `ACOsTests`, `CBBAAgentTest`, `RLearningTest` és `AgentTestUNC` konzolos, diszkrét eseményvezérelt batch futások: az eseménysor kiürülésekor automatikusan terminálnak.
- Futás közbeni megszakítás Linuxon és Windowson egyaránt: `Ctrl+C` (`SIGINT`).

---

## Érintett és új fájlok ezen az ágon

Összesen **48 érintett fájl** (+4474 / -471 sor) a `master` ághoz képest (mind a `simulator/src/main/java/` alatt): **17 módosított**, **6 átmozgatott/átnevezett** és **25 újonnan létrehozott** fájl (0 törölt fájl).

### Módosított meglévő fájlok

- **Ágens magosztályok, stratégiák és urban noise (13 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/AgentApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Capacity.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Deployment.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/MessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Submission.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/SwarmAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/FirstFitAgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/FloodingMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/GuidedSearchMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/MessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/urbannoise/NoiseSensor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/util/agent/AgentApplicationReader.java`
- **Meglévő demók és keretrendszer-hivatkozások (4 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RenewableWorkflowSimulation.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ScenarioBase.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/WorkflowSimulation.java`
- **Átmozgatott és átnevezett fájlok (`workflow/aco/` → `aco/`, 6 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAnt.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/ClusterMessenger.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/Medoids.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/Medoids.java`

### Újonnan létrehozott fájlok

- **Alkalmazás-szintű ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`, 5 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserApplication.java`
- **Specializált ágensek és üzenetkezelők (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`, 4 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedMessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/StandardResourceAgent.java`
- **Döntéshozó, CBBA és MAB alrendszer (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/`, 10 db):**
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
- **MAB / Reinforcement Learning (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/`, 3 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/MABTable.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/State.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/StateType.java`
- **Új demók (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/`, 3 db):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ACOsTests.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/CBBAAgentTest.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RLearningTest.java`

---

## Összefüggések és átfedések más ágakkal

- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - **Közvetlen előd — teljes körű kiváltás:** Az `aco-cbba-mab-apps` az `aco-for-applications` továbbfejlesztett, újabb `master` alapra (`7fe1d3d`, 2026-03-02) épülő utódja. Tartalmazza az összes ACO és CBBA funkciót, kiegészíti a **MAB megerősítéses tanulással** (`rl/*`, `MABLearningDecisionMaker`, `RLearningTest`), áthelyezi a `CBBAMessenger`-t az `agent/decision/` csomagba, a `StandardAgentTest` helyett a `ACOsTests` demót adja, és **javítja** az `aco-for-applications` fordítási hibáját (`AgentTestUNC.java` → `GuidedResourceAgent`).
- **`aco-cbba-mab-apps-refactor` (`aco-cbba-mab-apps-refactor_REPO_MAP_hu.md`):**
  - **Ugyanazon a napon (2026-05-22) készült párhuzamos port:** Az `aco-cbba-mab-apps-refactor` pontosan ugyanezt az ACO + CBBA + MAB integrációt viszi rá a Java 17-es `refactor` ágvonalra (amely 170 nem-ágens fájlt törölt). Ezzel szemben az `aco-cbba-mab-apps` a **nem-destruktív, `master`-kompatibilis párja**, amely megőrzi a teljes szimulátort (`fl/`, `workflow/`, `iot/`, `application/`, `prediction/`, `executor/`), a `*Workflow` ACO osztályokat és a `GuidedResourceAgent`/`GuidedMessageHandler` szétválasztást.
- **`master` (`master_REPO_MAP_hu.md`):**
  - Tiszta kompatibilitás: az ág egyetlen olyan fájlt sem módosít, amelyhez a `master` a `7fe1d3d` merge-base óta hozzányúlt volna.
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - Nincs funkcionális átfedés, de a `webadmin-refactor` a `simulator/` modult a gyökérbe mozgatta, így közvetett strukturális ütközésben állnak.
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`) és `gh-pages` (`gh-pages_REPO_MAP_hu.md`):**
  - Nincs funkcionális vagy fájl-szintű átfedés.

---

## Redundáns adatok és kódduplikációk

- **Nagymértékű demó-kódduplikáció (`demo/`):**
  - A `ACOsTests.java` (617 sor), `CBBAAgentTest.java` (419 sor), `RLearningTest.java` (446 sor) és `AgentTestUNC.java` (~404 sor) egymás közel teljes másolatai: a csomópont-, hálózat-, topológia- és alkalmazás-inicializáló blokk négyszer szerepel, miközben gyakorlatilag csak a választott `ResourceAgent` és `DecisionMaker` példányosítása tér el.
- **Párhuzamos `*Workflow` és `*Application` ACO osztályok (`aco/`):**
  - `CentralisedAntOptimiserWorkflow` vs. `CentralisedAntOptimiserApplication`, `DecentralisedAntOptimiserWorkflow` vs. `DecentralisedAntOptimiserApplication`, `DecentralisedAntWorkflow` vs. `DecentralisedAntApplication`, `ClusterMessengerWorkflow` vs. `ClusterMessengerApplication` — közös absztrakt ősosztály vagy generikus interfész helyett párhuzamosan duplikált feromon-/hangyalogika.
- **Szinkron/aszinkron CBBA duplikáció (`agent/decision/`):**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` és `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` jelentős átfedő csomagépítési, licitálási és konszenzuskezelési kódot ismétel meg.
- **Erős csatolás a `DecisionMaker` alaposztályban:**
  - A `DecisionMaker` közvetlen publikus `CBBAResourceAgent CBBASender` és `StandardResourceAgent standardSender` mezőket tart fent, megtörve a polimorfizmust.
- **Beégetett fejlesztői útvonalak a demókban:**
  - Mindhárom új demó tartalmazza a lokális `"C:\\Users\\schwa\\Szakdolgozat\\swarm-deployment-main\\for_simulator"` útvonalat.

---

## Várható merge-ütközések (konfliktusok)

- **`origin/aco-cbba-mab-apps` → `master` irányban:** A `git merge-tree --write-tree master origin/aco-cbba-mab-apps` ellenőrzés alapján **0 közvetlen Git merge-ütközés** lép fel — a merge automatikusan és tisztán végrehajtható.
- **Szemantikai és API-szintű kockázatok, amelyeket merge-kor ellenőrizni kell:**
  - **Absztrakt `ResourceAgent`:** A `ResourceAgent` absztrakttá tétele eltör minden olyan külső vagy párhuzamos ágon lévő kódot, amely közvetlenül `new ResourceAgent(...)`-et hív.
  - **`MessagingStrategy` szűkítése:** A `MessagingStrategy.filterAgents(...)` szignatúrája `ResourceAgent`-ről `GuidedResourceAgent`-re szűkült, ami eltöri a `ResourceAgent`-tel dolgozó egyéni üzenetstratégiákat.
  - **`workflow/aco/` → `aco/` csomagátnevezés:** Minden olyan párhuzamos ággal vagy külső projekttel ütközik, amely `hu.u_szeged.inf.fog.simulator.workflow.aco.*` importokat használ.
  - **Viselkedésváltozás a `FirstFitAgentStrategy.java`-ban:** Az erőforrás-ellenőrzés `<=`-ről `<`-re változott (`requiredCpu < capacity.cpu` stb., `//< is needed, not <=!` megjegyzéssel), ami megváltoztatja a pontosan illeszkedő allokációk eredményét — ellenőrizendő, hogy ez szándékos és nem okoz regressziót.
  - **Ütközés testvérágakkal:** Az `aco-for-applications` és `aco-cbba-mab-apps-refactor` ágakkal közvetlenül ütközik, mivel ugyanazt a funkciókészletet implementálják — a `master`-be kizárólag egyet (lehetőleg ezt az ágat) szabad beolvasztani.

---

## Integrációs / Merge terv

1. **Használd ezt az ágat az ACO + CBBA + MAB integráció alapjaként:**
   - A három rokon ág (`aco-for-applications`, `aco-cbba-mab-apps`, `aco-cbba-mab-apps-refactor`) közül az `aco-cbba-mab-apps` az egyetlen, amely **0 Git konfliktussal**, a `master` összes meglévő moduljának (FL, Workflow, IoT, Prediction, Executor) megőrzésével integrálható. Beolvasztása után az elavult, nem forduló `aco-for-applications` ág nyugdíjazható.
2. **Merge előtti vagy közvetlen merge utáni tisztítás:**
   - Távolítsd el a beégetett fejlesztői útvonalakat (`C:\Users\schwa\...`, `/home/markusa/...`) az új demókból (helyette környezeti változó vagy opcionális CLI-argumentum használata javasolt).
   - Ellenőrizd a `FirstFitAgentStrategy.java` `<` vs. `<=` módosítását, hogy nem sérti-e a meglévő allokációs elvárásokat.
   - Győződj meg róla, hogy a merge a `master` aktuális `simulator/pom.xml` fájlját (`commons-math3:3.6.1`) tartja meg (a `commons-collections4` felesleges).
3. **Kódduplikációk és architekturális adósság csökkentése:**
   - A `DecisionMaker` publikus `CBBASender` / `standardSender` mezőinek refaktorálása típusbiztos generikus (`DecisionMaker<T extends ResourceAgent>`) vagy közös `ResourceAgent` interfészre.
   - A `CBBAExecutor` / `AsyncCBBAExecutor` és `CBBABasedDecisionMaker` / `AsyncCBBABasedDecisionMaker` közös logikájának, valamint a `*Workflow` és `*Application` ACO osztályok közös feromon-/hangyalogikájának kiemelése absztrakt ősosztályba.
   - Az `ACOsTests`, `CBBAAgentTest`, `RLearningTest` és `AgentTestUNC` közös szimuláció-inicializáló kódjának kiemelése egy közös, paraméterezhető bázisosztályba.
4. **Tesztelés és verifikáció:**
   - Adj hozzá minimálisan 1-1 JUnit smoke tesztet a centralizált/decentralizált ACO, a szinkron/aszinkron CBBA és a `MABLearningDecisionMaker` / `MABTable` folyamatokra.
   - Futtasd le a teljes tesztkészletet (`mvn test -Dtest='!FeatureManagerTest'`), beleértve a `master` FL és workflow tesztjeit is, a regressziók kizárására.
