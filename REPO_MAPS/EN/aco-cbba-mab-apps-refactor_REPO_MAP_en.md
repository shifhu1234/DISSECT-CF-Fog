# Branch: `aco-cbba-mab-apps-refactor`

> **Status Summary:** `aco-cbba-mab-apps-refactor` (remote ref: `origin/aco-cbba-mab-apps-refactor`, latest commit: `65a5a9e`) is a **Java 17–upgraded, heavily restructured, agent-focused development branch**. Built on top of the `refactor` branch lineage's new application model and package structure, it integrates application-level **ACO** (Ant Colony Optimization), synchronous/asynchronous **CBBA** (Consensus-Based Bundle Algorithm), and **MAB** (Multi-Armed Bandit) reinforcement learning (RL) decision-making algorithms, while deleting most non-agent simulator modules (170 files).

---

## What does it add or remove compared to `master`?

- **Branch age and latest commits:**
  - Merge-base with `master`: `818da78` (**2026-01-05**, `Merge pull request #33 from sed-inf-u-szeged/feature-guided-branch2`).
  - Unique commits (`master..origin/aco-cbba-mab-apps-refactor`, 22 total):
    - `28cad53` — **2026-02-18** (`java 17 update, new app model and structure`)
    - `c87a6f3` — **2026-02-27** (`Improve thermal-aware scaling policy`)
    - `81fc535` / `365b361` — **2026-03-05** (`Refine predictive scaling algorithm`)
    - `18bfcb9` / `6d88641` / `bae96a2` / `31c5d3c` / `7e4dc9b` — **2026-03-20..26** (scaling refactor, batch scale-up, `ScalableGreedySwarmAgent`, ICE26 orchestration algorithms)
    - `39d3526` — **2026-04-02** (`added DT main for testing`)
    - `65a5a9e` — **2026-05-22** (`Integrated ACO, CBBA, MAB for applications for the refactor branch`, +3,548 / -343 lines, 35 files)
  - The branch is ~7 months behind the latest `master` state (`6fdee6f`, 2026-12-14).
- **What does it add over `master`?**
  - **MAB (Multi-Armed Bandit) Reinforcement Learning layer (`rl/` + `MABLearningDecisionMaker`):** New `hu.u_szeged.inf.fog.simulator.rl` package (`MABTable`, `State`, `StateType`) and `MABLearningDecisionMaker`, which dynamically selects between synchronous and asynchronous CBBA decision makers using a reward table and pull counts (`pulls`) indexed by task-group `State`.
  - **Application-level ACO optimization (`aco/`):** Generalizes the former `workflow/aco` package into centralized (`CentralisedAnt`, `CentralisedAntOptimiserApplication`) and decentralized (`DecentralisedAntApplication`, `DecentralisedAntOptimiserApplication`, `ClusterMessengerApplication`) application-allocation ant colony optimizers, plus `ClusterSorter`.
  - **Synchronous and asynchronous CBBA decision-making (`agent/decision/` + `CBBAResourceAgent`):** Full consensus-based bundle allocation implementation (`CBBABasedDecisionMaker`, `CBBAExecutor`, `AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`, `CBBAMessenger`, `CBBAResourceAgent`).
  - **Refactored abstract `ResourceAgent` and `DecisionMaker` architecture:** `ResourceAgent` becomes an abstract base class (`StandardResourceAgent`, `CBBAResourceAgent` subclasses), and offer generation/decision-making is organized under `DecisionMaker` (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`, `MABLearningDecisionMaker`).
  - **New application model, scaling agents, and Java 17 DISSECT-CF core (`refactor` lineage):**
    - Embedded DISSECT-CF core (`hu.mta.sztaki.lpds.cloud.simulator.*`) upgraded to Java 17 (23 core files + 13 test files updated, new `RandomSchedulerTest`).
    - Reorganized agent packages: `agent/management/` (`SwarmAgent`, `ForecastBasedSwarmAgent`, `GreedyNoiseSwarmAgent`, `ScalableGreedySwarmAgent` with predictive, thermal-aware, and large-scale batch scale-up policies), `agent/application/{dummy,noise}/`, `agent/strategy/{mapping,message}/`, `agent/util/`, `common/{node,util}/`.
    - 6 runnable agent demos (`BroadcastAndAntsDemo`, `CBBADemo`, `RLearningDemo`, `NoiseClassDemo`, `DummyAppDemo`, `DigitalTwinDemo`), JSON example configs (`App-1921.json.example`, `UNC.json.example`, `dt-input.json.example`), Python generator (`unc-gen.py`), and 2 new agent JUnit tests (`FirstFitTest`, `ResourceAgentCapacityValidationTest`).
- **What does it remove or lack compared to `master`?**
  - **170 existing simulator files deleted:** Commit `28cad53` stripped nearly all non-agent modules from `simulator/`:
    - Entire `fl/` (Federated Learning) module and demos (`LPDS_FL_*.xml`),
    - Entire `workflow/` module (except the moved `aco/` classes) and `WORKFLOW_examples/`,
    - Entire `prediction/` module and `FeatureManagerTest`,
    - Entire `iot/`, `application/`, `energyprovider/`, `provider/`, `pliant/`, `util/xml/`, `util/tosca/`, `util/result/`, legacy `demo/*` and `demo/simple/*`, `TOSCA_examples/`, and visualization Python scripts (`DAG.py`, `map.py`, `clusterMap.py`, `requirement.txt`).
  - **Missing all post–January 2026 `master` developments:** The entire decentralized Gossip and hierarchical FL co-simulation framework (`fl/gossip/*`, `fl/cosim/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), `commons-math3:3.6.1`, `prediction` cross-platform fixes, and the OpenStreetMap tile-provider fix.

---

## Technology and version differences

- **`simulator/pom.xml`:**
  - **Java version bump:** `<maven.compiler.release>` **11 → 17** (JDK 17+ is required to compile and run).
  - **Updated dependencies:**
    - `org.junit.jupiter:junit-jupiter-api` `5.9.0` → `5.9.3`
    - `org.apache.commons:commons-lang3` `3.8.1` → `3.12.0`
    - `org.eclipse.collections:eclipse-collections` `11.1.0` → `12.0.0.M1` (+ explicit `eclipse-collections-api` `12.0.0.M1`)
  - **New dependencies:**
    - `it.unimi.dsi:dsiutils` `2.7.3`
    - `org.apache.commons:commons-collections4` `4.2`
  - **Missing dependency compared to `master`:** `org.apache.commons:commons-math3:3.6.1` (added later on `master` for Gossip FL).
  - **Maven plugins:** Same versions (`maven-compiler-plugin` `3.8.1`, `maven-surefire-plugin` `3.1.0`, `maven-assembly-plugin` `3.5.0`, `maven-checkstyle-plugin` `3.2.1`); `simulator/src/main/resources/checkstyle/checkstyle-suppressions.xml` updated.
- **Other modules (`executor/`, `predictor-ui/`, `harness/`):**
  - `executor/pom.xml` still targets Java 11, but is **incompatible** with the JAR produced by this branch due to the deleted `util/result/*` and `demo/XMLSimulation` classes.
  - `harness/` (Python 3.12 / PyTorch) does not exist on this branch.
- **Impact on `master`'s known build/test issues:**
  - **`FeatureManagerTest` NPE:** **Does not occur** on this branch because the entire `prediction/` module and `FeatureManagerTest.java` were deleted.
  - **`ParallelUsageTest` and `PowerMeterTest` (flaky timeouts):** Both test classes were updated during the Java 17 DISSECT-CF core upgrade, though real-time timeout thresholds may still be sensitive under load.
  - **Checkstyle warnings:** `failOnViolation=false` remains unchanged, affecting far fewer files due to the 170 deletions.

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

**Prerequisites:** Installed **JDK 17+** and **Apache Maven 3.8+**.

### Clone and checkout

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

### Build, test, and run branch demos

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

### Shutdown

- All demos above are console-based discrete-event batch runs that terminate automatically once the event queue drains.
- To interrupt a running simulation on either Linux or Windows, press `Ctrl+C` (`SIGINT`).

---

## Affected and new files on this branch

In total, **51 new**, **48 modified**, **11 renamed/moved**, and **170 deleted** files compared to `master` (all inside `simulator/`).

### Modified, moved, and deleted existing files

- **Build and configuration (3 files):**
  - `simulator/.gitignore`
  - `simulator/pom.xml`
  - `simulator/src/main/resources/checkstyle/checkstyle-suppressions.xml`
- **DISSECT-CF IaaS core engine (23 modified files under `simulator/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/`):**
  - `DeferredEvent.java`, `energy/AggregatedEnergyMeter.java`, `energy/EnergyMeter.java`, `energy/powermodelling/LinearConsumptionModel.java`, `energy/powermodelling/PowerState.java`, `energy/specialized/IaaSEnergyMeter.java`, `energy/specialized/PhysicalMachineEnergyMeter.java`, `iaas/IaaSService.java`, `iaas/PhysicalMachine.java`, `iaas/VMManager.java`, `iaas/VirtualMachine.java`, `iaas/pmscheduling/CapacityChangeManager.java`, `iaas/pmscheduling/MultiPMController.java`, `iaas/resourcemodel/FreqSyncer.java`, `iaas/vmscheduling/SmallestFirstScheduler.java`, `iaas/vmscheduling/pmiterators/RandomIterator.java`, `io/NetworkNode.java`, `io/Repository.java`, `io/StorageObject.java`, `notifications/LoopedDispatcher.java`, `util/CloudLoader.java`, `util/PowerTransitionGenerator.java`, `util/SeedSyncer.java`
- **Agent core classes (9 modified files under `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`):**
  - `AgentApplication.java`, `Capacity.java`, `Deployment.java`, `MessageHandler.java`, `Offer.java`, `ResourceAgent.java`, `Submission.java`, `forecast/ForecasterManager.java`, `forecast/ForecasterWorker.java`
- **Modified DISSECT-CF tests (13 files under `simulator/src/test/java/at/ac/uibk/dps/cloud/simulator/test/`):**
  - `IaaSRelatedFoundation.java`, `complex/ParallelUsageTest.java`, `simple/DeferredEventTest.java`, `simple/StateDependentTest.java`, `simple/cloud/IaaSServiceTest.java`, `simple/cloud/PowerMeterTest.java`, `simple/cloud/RepositoryTest.java`, `simple/cloud/ResourceConsumptionTest.java`, `simple/cloud/ResourceSpreadingTest.java`, `simple/cloud/VMTest.java`, `simple/cloud/pmscheduler/AlwaysOnMachinesTest.java`, `simple/cloud/pmscheduler/SchedulerDependentTest.java`, `simple/cloud/vmscheduler/RoundRobinTest.java`
- **Renamed / moved files (11 files):**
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
- **Deleted packages and files summary (170 files):**
  - Entire `application/`, `demo/` (including `demo/simple/`), `energyprovider/`, `fl/`, `iot/`, `node/`, `pliant/`, `prediction/`, `provider/`, `util/` (including `util/xml/`, `util/tosca/`, `util/result/`), `workflow/` (except the 4 moved ACO files), legacy `agent/SwarmAgent.java`, `agent/agentstrategy/{DirectMapping,FirstFit}AgentStrategy.java`, `agent/urbannoise/*`, `test/prediction/FeatureManagerTest.java`, as well as `resources/demo/{LPDS_FL_*.xml, TOSCA_examples/*, WORKFLOW_examples/*, AGENT_examples/app_input.json.example}` and `resources/script/{DAG.py, clusterMap.py, map.py, requirement.txt}`.

### Newly created files (51 files)

- **Application-level ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
- **MAB / Reinforcement Learning (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/MABTable.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/State.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/StateType.java`
- **Specialized agents, decision makers, and strategies (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`):**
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
- **Application models, demos, and utilities (`agent/application/`, `agent/demo/`, `agent/util/`, `common/`):**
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
- **Resources, scripts, and new tests:**
  - `simulator/src/main/resources/demo/AGENT_examples/App-1921.json.example`
  - `simulator/src/main/resources/demo/AGENT_examples/UNC.json.example`
  - `simulator/src/main/resources/demo/AGENT_examples/dt-input.json.example`
  - `simulator/src/main/resources/script/agent/unc-gen.py`
  - `simulator/src/test/java/at/ac/uibk/dps/cloud/simulator/test/simple/cloud/vmscheduler/RandomSchedulerTest.java`
  - `simulator/src/test/java/hu/u_szeged/inf/fog/simulator/agent/FirstFitTest.java`
  - `simulator/src/test/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgentCapacityValidationTest.java`

---

## Relationships and overlaps with other branches

- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - **Direct functional and code overlap:** `aco-cbba-mab-apps-refactor` is an enhanced port of `aco-for-applications` onto the `refactor` lineage. Both share application-level ACO (`aco/*Application`, `ClusterSorter`), sync/async CBBA (`CBBAResourceAgent`, `CBBAExecutor`, `AsyncCBBAExecutor`), `StandardResourceAgent`, and the `DecisionMaker` layer.
  - **Key differences:** This branch adds the **MAB reinforcement learning** layer (`rl/*`, `MABLearningDecisionMaker`, `RLearningDemo`), drops `GuidedResourceAgent`/`GuidedMessageHandler` (integrating guided search under `agent/strategy/message/`), and omits the `*Workflow` ACO classes since `workflow/` was deleted.
- **`master` (`master_REPO_MAP_hu.md`):**
  - Severe structural divergence: while `master` retained all modules and added the Gossip FL framework, this branch upgraded to Java 17, reorganized agent/common packages, and deleted all non-agent simulator modules.
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - No functional overlap, but structurally and API-incompatible (`webadmin-refactor` moved `simulator/` to root and extends `SimulatorJobResult`, which is deleted here).
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`) and `gh-pages` (`gh-pages_REPO_MAP_hu.md`):**
  - No functional overlap (`FL-Module` is an already-merged historical branch and `fl/` is deleted here; `gh-pages` is an orphan documentation branch).
- **Related unmapped remote branches:**
  - `origin/refactor` (`965da5d`): shares the exact `28cad53`..`39d3526` refactor lineage onto which commit `65a5a9e` was added.
  - `origin/aco-cbba-mab-apps` (`6684538`): likely the non-refactored (`master`-aligned) counterpart of the same ACO + CBBA + MAB integration.

---

## Redundant data and code duplication

- **Substantial demo code duplication (`agent/demo/`):**
  - `BroadcastAndAntsDemo.java` (222 lines), `CBBADemo.java` (384 lines), `RLearningDemo.java` (218 lines), `NoiseClassDemo.java` (350 lines), and `DummyAppDemo.java` (147 lines) duplicate significant simulation and topology setup boilerplate despite sharing `Config.java`.
- **CBBA sync/async duplication:**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` and `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` repeat bundle construction, bidding, and messaging logic without a shared base class.
- **Tight coupling in `DecisionMaker`:**
  - `DecisionMaker` holds direct public `CBBAResourceAgent CBBASender` and `StandardResourceAgent standardSender` fields (the same architectural debt as on `aco-for-applications`), breaking polymorphism.
- **Unused dependencies left in `simulator/pom.xml`:**
  - Even after deleting `prediction/`, `util/xml/`, `util/tosca/`, and `workflow/`, `sqlite-jdbc`, `jaxb-api`/`jaxb-impl`/`jaxb-core`, `dom4j`, `snakeyaml`, and `android-json` remain declared in `pom.xml`, and `eclipse-collections` uses a non-final milestone release (`12.0.0.M1`).

---

## Expected merge conflicts

Based on `git merge-tree --write-tree master origin/aco-cbba-mab-apps-refactor`, a direct merge produces **22 direct Git `modify/delete` conflicts** (all files deleted on this branch during the `28cad53` refactor and subsequently modified on `master`):

- **Federated Learning module (14 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/{EvaluationEvent,FLAggregator,FLEdgeDevice,FLOrchestrator,GlobalModelBroadcastEvent,RoundTimeoutEvent}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/demos/{FLHolographicUseCase_S0..S4,FLSimulationExample}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/util/EnergyDataCollectorFL.java`
  - `simulator/src/main/resources/demo/LPDS_FL_Holographic.xml`
- **Prediction module (6 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/{PredictionSimulation,PredictionSimulationDefinition}.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/prediction/FeatureManager.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/prediction/communication/launchers/{ElectronLauncher,Launcher,PredictorLauncher}.java`
- **Utilities and scripts (2 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/util/SimRandom.java`
  - `simulator/src/main/resources/script/map.py`
- **Severe semantic and compilation conflicts:**
  - Moving `ComputingAppliance` (`node/` → `common/node/`), `SimLogger`/`ScenarioBase`/`GeoLocation`/`EnergyDataCollector` (`util/`/`iot/mobility/` → `common/util/`), and `workflow/aco/` → `aco/`, making `ResourceAgent` abstract, and changing DISSECT-CF Java 17 APIs **break every remaining `master` module** (`fl/`, `workflow/`, `iot/`, `application/`, `prediction/`, `executor/`).

---

## Integration / Merge plan

1. **Do not perform a direct `git merge` into `master`:** The 170 deleted files and 22 `modify/delete` conflicts would wipe out `master`'s FL, IoT, Workflow, Prediction, and Executor functionality. Split integration into **two independent, selective phases** (and first compare with the sibling `origin/aco-cbba-mab-apps` and `origin/refactor` branches).
2. **Phase 1 — Selectively port the unique algorithms (`65a5a9e`):**
   - Port `aco/`, `rl/`, `agent/decision/`, `CBBAResourceAgent`, `StandardResourceAgent`, and the new demos/tests either onto `master`'s existing package structure or—if the `refactor` lineage is adopted as a standalone v2 track—directly onto `origin/refactor`.
   - Preserve `workflow/aco/` classes so workflow simulations remain intact, while extracting shared pheromone/ant logic into a common abstract base class.
3. **Phase 2 — Handle the Java 17 + DISSECT-CF core upgrade as a separate PR:**
   - Only merge the `hu.mta.sztaki.lpds.cloud.simulator.*` update and `<maven.compiler.release>17</maven.compiler.release>` into `master` after adapting `fl/`, `workflow/`, `iot/`, `prediction/`, and `executor/`, replacing the `12.0.0.M1` milestone `eclipse-collections` with a stable release, and keeping `master`'s `commons-math3:3.6.1` dependency.
4. **Eliminate duplication and architectural debt before merging:**
   - Refactor `DecisionMaker`'s public `CBBASender` / `standardSender` fields into a type-safe generic (`DecisionMaker<T extends ResourceAgent>`) or shared `ResourceAgent` reference.
   - Extract shared logic from `CBBAExecutor` / `AsyncCBBAExecutor` and `CBBABasedDecisionMaker` / `AsyncCBBABasedDecisionMaker` into abstract base classes.
   - Consolidate shared topology and simulation setup across `agent/demo/*Demo.java` into a parameterized runner.
5. **Verification:**
   - Alongside `FirstFitTest`, `ResourceAgentCapacityValidationTest`, and `RandomSchedulerTest`, add at least one smoke JUnit test each for ACO, CBBA, and MAB (`MABLearningDecisionMaker` / `MABTable`), then run full `mvn test` across all retained modules.
