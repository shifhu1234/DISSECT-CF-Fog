# Ág: `aco-for-applications`

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok:**
  - Merge-base a `master`-rel: `a8fce7c` (**2025-11-18**, `Implement per-device prediction pipeline`).
  - Saját commitok (`master..origin/aco-for-applications`, 5 db):
    - `e99fad2` — **2025-10-15** (`initial version of the centralized aco for applications`)
    - `a55f402` — **2025-11-20** (`finished ACOs, CBBAs`)
    - `c6db7d3` — **2025-11-20** (`Merge branch 'master' into aco-for-applications`)
    - `57260c8` — **2026-01-06** (`Merged with Guided Search`)
    - `09b2d81` — **2026-01-06** (`Fixing some conflicts`)
  - Az ág ~11 hónappal elmarad a `master` legfrissebb állapotától (`6fdee6f`, 2026-12-14).
- **Mivel tud többet a `master`-nél?**
  - **Alkalmazás-szintű ACO (Ant Colony Optimization) erőforrás-allokáció és klaszterezés:** A korábbi `workflow/aco` csomagot általánosítja és kiemeli a `hu.u_szeged.inf.fog.simulator.aco` csomagba, majd bevezeti az alkalmazás-orientált centralizált (`CentralisedAntOptimiserApplication`) és decentralizált (`DecentralisedAntOptimiserApplication`, `DecentralisedAntApplication`, `ClusterMessengerApplication`) hangyakolónia-optimalizálókat, valamint a sávszélesség-, késleltetés- és áralapú `ClusterSorter` rangsorolót.
  - **CBBA (Consensus-Based Bundle Algorithm) döntéshozatal:** Szinkron (`CBBABasedDecisionMaker`, `CBBAExecutor`) és aszinkron (`AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`) konszenzusalapú csomag-allokációs algoritmus saját üzenetküldővel (`CBBAMessenger`) és ügynökkel (`CBBAResourceAgent`).
  - **Absztrakt `ResourceAgent` hierarchia és `DecisionMaker` réteg:** A `ResourceAgent` osztályt absztrakttá alakítja, és három specializált implementációra bontja (`StandardResourceAgent`, `CBBAResourceAgent`, `GuidedResourceAgent` + `GuidedMessageHandler`), miközben az ajánlatgenerálást és döntéshozatalt a `hu.u_szeged.inf.fog.simulator.agent.decision.DecisionMaker` alá szervezi (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`).
  - **Új futtatható ágens-demók:** `StandardAgentTest` (broadcast / ACO döntéshozókhoz) és `CBBAAgentTest` (szinkron/aszinkron CBBA-hoz).
- **Mivel tud kevesebbet a `master`-nél?**
  - **Fordítási hiba az ágon:** A `ResourceAgent` absztrakttá tétele után a `Guided Search` merge (`57260c8`) érintetlenül hagyta az `AgentTestUNC.java` fájlt, amely továbbra is 10 helyen közvetlenül `new ResourceAgent(...)`-et példányosít (`GuidedResourceAgent` helyett), így a projekt ezen az ágon nem fordul le javítás nélkül.
  - Hiányoznak belőle a `master` 2025. november utáni fejlesztései:
    - A `agent/forecast` alrendszer (`ForecasterManager`, `ForecasterWorker`).
    - A teljes bővített Federated Learning és decentralizált Gossip FL keretrendszer (`fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/run/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`).
    - A `prediction` modul 2026-os cross-platform javításai (`edc5224`) és az OpenStreetMap tile-szolgáltató javítása (PR #39).
  - **Nincsenek új egységtesztek:** Az ág 0 új JUnit tesztosztályt ad hozzá az ACO/CBBA/DecisionMaker kódhoz.

---

## Technológiai és verzióeltérések

- **`simulator/pom.xml`:** Az ág a merge-base (`a8fce7c`) óta **nem módosította** a `pom.xml`-t (Java 11, Maven). A `master`-hez képest hiányzik belőle az `org.apache.commons:commons-math3:3.6.1` függőség (amelyet a Gossip FL adott hozzá később).
- **`executor/pom.xml`:** Megegyezik a `master`-rel.
- **`predictor-ui/` és `harness/`:** A `harness/` nem létezik ezen az ágon; a `predictor-ui/scripts/requirements.txt` régebbi csomagverziókat rögzít, mint a `master`.
- **Hatás a `master` ismert build/teszt hibáira:**
  - A `FeatureManagerTest` `NullPointerException` hibát, a Checkstyle figyelmeztetéseket és a két flaky DISSECT-CF timeout tesztet (`ParallelUsageTest`, `PowerMeterTest`) az ág nem érinti és nem javítja.
  - Emellett bevezet egy **új fordítási hibát** (`AgentTestUNC.java`: absztrakt `ResourceAgent` példányosítása), amely megállítja a `mvn compile` / `mvn package` futását.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

> **Figyelmeztetés:** Az `origin/aco-for-applications` ágon a `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java` fordítási hibát okoz (`ResourceAgent is abstract; cannot be instantiated`). A fordításhoz az `AgentTestUNC.java`-ban a `new ResourceAgent(...)` hívásokat `new GuidedResourceAgent(...)`-re kell cserélni (vagy a fájlt kizárni a fordításból).

### Klónozás és ág lekérése

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-for-applications
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout aco-for-applications
```

### Build, tesztelés és az ág demóinak indítása

**Linux (bash/zsh):**
```bash
cd simulator
mvn clean package -Dtest='!FeatureManagerTest' -Dcheckstyle.skip=true
mvn test -Dtest='!FeatureManagerTest'
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.StandardAgentTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.CBBAAgentTest
```

**Windows (PowerShell):**
```powershell
cd simulator
mvn clean package "-Dtest=!FeatureManagerTest" "-Dcheckstyle.skip=true"
mvn test "-Dtest=!FeatureManagerTest"
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.StandardAgentTest
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.CBBAAgentTest
```

### Leállítás

- A `StandardAgentTest` és `CBBAAgentTest` konzolos, diszkrét eseményvezérelt batch futások: az eseménysor kiürülésekor automatikusan leállnak.
- Futás közbeni megszakítás Linuxon és Windowson egyaránt: `Ctrl+C` (`SIGINT`).

---

## Érintett és új fájlok ezen az ágon

### Módosított, átmozgatott és törölt meglévő fájlok

- **Módosított meglévő fájlok:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/AgentApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Capacity.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Deployment.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/MessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Submission.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java` *(a Guided Search merge hozta be; tartalma megegyezik a `master`-rel)*
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RenewableWorkflowSimulation.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ScenarioBase.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/WorkflowSimulation.java`
- **Átmozgatott és átnevezett fájlok (`workflow/aco/` → `aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAnt.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/ClusterMessenger.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/Medoids.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/Medoids.java`
- **Törölt régi fájlok (már a `master`-ről is törölve lettek PR #33-ban):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/AgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/FirstFitAgentStrategy.java`

### Újonnan létrehozott fájlok

- **Alkalmazás-szintű ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserApplication.java`
- **Specializált ágensek és üzenetkezelők (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAMessenger.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedMessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/StandardResourceAgent.java`
- **Döntéshozó és CBBA alrendszer (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/BroadcastBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecisionMaker.java`
- **Új demók (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/CBBAAgentTest.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/StandardAgentTest.java`
- **Guided Search merge által behozott fájlok (a `master`-en is léteznek PR #33 óta, részben eltérő tartalommal):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/AgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/DirectMappingAgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/FirstFitAgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/SimulatedAnnealing.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/FloodingMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/GuidedSearchMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/MessagingStrategy.java`

---

## Összefüggések és átfedések más ágakkal

- **`master` (`master_REPO_MAP_hu.md`):**
  - Erős strukturális átfedés az `agent/` (PR #33 `feature-guided-branch2` / Guided Search és Simulated Annealing) és a `workflow/aco/` csomagban. Mindkét ág függetlenül vette át a Guided Search változásait, de eltérő `ResourceAgent` architektúrával (a `master`-en `ResourceAgent` konkrét osztály, itt absztrakt alaposztály).
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - Nincs funkcionális vagy fájl-szintű átfedés (`FL-Module` kizárólag a `fl/` csomagot érinti, ráadásul már beolvasztott történeti ág).
- **Megjegyzés a repó további ágairól:** A repóban léteznek `aco-cbba-mab-apps` és `aco-cbba-mab-apps-refactor` remote ágak is, amelyek várhatóan közvetlen továbbfejlesztései/átfedései ennek az ágnak (térképezésük külön történik).

---

## Redundáns adatok és kódduplikációk

- **Nagymértékű demó-duplikáció (~80%+ átfedés):**
  - A `CBBAAgentTest.java` (375 sor) és a `StandardAgentTest.java` (362 sor) egymásnak és az `AgentTestUNC.java`-nak (404 sor) közel teljes copy-paste másolatai (mindössze ~69 sor eltéréssel a két új fájl között — gyakorlatilag csak a példányosított ügynöktípus és `DecisionMaker` különbözik).
- **Párhuzamos `*Workflow` / `*Application` ACO osztályok:**
  - `CentralisedAntOptimiserWorkflow` vs. `CentralisedAntOptimiserApplication`, `DecentralisedAntOptimiserWorkflow` vs. `DecentralisedAntOptimiserApplication`, `DecentralisedAntWorkflow` vs. `DecentralisedAntApplication`, `ClusterMessengerWorkflow` vs. `ClusterMessengerApplication` — közös absztrakt ősosztály vagy generikus interfész helyett párhuzamosan duplikált logika.
- **CBBA szinkron/aszinkron duplikáció:**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` és `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` jelentős átfedő csomagépítési és üzenetkezelési logikát tartalmaz.
- **Erős csatolás a `DecisionMaker` alaposztályban:**
  - A `DecisionMaker` közvetlenül publikus `CBBAResourceAgent CBBASender` és `StandardResourceAgent standardSender` mezőket tart fent, megtörve a polimorfizmust.

---

## Várható merge-ütközések (konfliktusok)

A `git merge-tree` ellenőrzés alapján a `master` ágba történő merge **6 fájlban okoz közvetlen Git ütközést**:

- **Tartalmi (`content`) ütközések:**
  1. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/AgentApplication.java`
  2. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/MessageHandler.java`
  3. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
- **`add/add` ütközések (mindkét ág függetlenül adta hozzá a Guided Search merge miatt):**
  4. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/FloodingMessagingStrategy.java`
  5. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/GuidedSearchMessagingStrategy.java`
  6. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/MessagingStrategy.java`
- **További szemantikai / fordítási kockázat:**
  - A `ResourceAgent` absztrakttá tétele eltöri az `AgentTestUNC.java` fordítását (valamint minden más, `new ResourceAgent(...)` hívást használó külső vagy párhuzamos ági kódot).
  - A `workflow/aco` → `aco` csomagátnevezés minden olyan párhuzamos ággal ütközik, amely `hu.u_szeged.inf.fog.simulator.workflow.aco.*` importokat használ.

---

## Integrációs / Merge terv

1. **Ütközések feloldása a `master` aktuális állapotára építve:**
   - A `messagestrategy/*` (`add/add`) ütközéseknél össze kell fésülni a `master` PR #33 utáni javításait (beleértve a `ForecasterManager` / `SwarmAgent` kompatibilitást) az `aco-for-applications` absztrakt `ResourceAgent` / `GuidedResourceAgent` típusaival.
   - Az `AgentApplication.java`, `MessageHandler.java` és `ResourceAgent.java` fájlokban meg kell őrizni a `master` `forecast` integrációját és a `DecisionMaker` alapú bővíthetőséget.
2. **Azonnali fordítási hiba javítása:**
   - Az `AgentTestUNC.java`-ban cserélni kell a `new ResourceAgent(...)` példányosításokat `new GuidedResourceAgent(...)`-re (vagy a `ResourceAgent`-et visszamenőleg kompatibilis módon megtervezni).
3. **Duplikációk felszámolása merge előtt/közben:**
   - A `CBBAAgentTest`, `StandardAgentTest` és `AgentTestUNC` közös szimulációs felépítését célszerű egyetlen közös bázisba/runnerbe (`AgentScenarioBase` vagy paraméterezett `AgentTestUNC`) kiemelni, ahol a `ResourceAgent` és `DecisionMaker` típusa paraméterként választható.
   - A `DecisionMaker` publikus `CBBASender` / `standardSender` mezőit generikus vagy közös `ResourceAgent` referenciára érdemes refaktorálni.
   - A `*Workflow` és `*Application` ACO osztályok közös feromon-/hangyalogikáját, valamint a `CBBAExecutor` / `AsyncCBBAExecutor` közös részeit célszerű absztrakt ősosztályba vonni.
4. **Ellenőrzés és tesztek:**
   - Merge után minimálisan 1-1 smoke JUnit teszt hozzáadása javasolt a `StandardAgentTest` (ACO) és `CBBAAgentTest` (CBBA) folyamatokra, majd `mvn test -Dtest='!FeatureManagerTest'` futtatása a regressziók kizárására.
   - Ha a repóban lévő későbbi `aco-cbba-mab-apps` / `aco-cbba-mab-apps-refactor` ágak ennek a továbbfejlesztései, érdemes előbb azok tartalmát összevetni, és a legfrissebb, már refaktorált ágat integrálni ehelyett.
