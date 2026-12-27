# Branch: `aco-cbba-mab-apps`

> **Status summary:** `aco-cbba-mab-apps` (remote ref: `origin/aco-cbba-mab-apps`, latest commit: `6684538`) is a **Java 11, `master`-compatible feature branch** that preserves all existing `master` modules (FL, Workflow, IoT, Prediction, Executor) while integrating application-level **ACO** (Ant Colony Optimization), synchronous/asynchronous **CBBA** (Consensus-Based Bundle Algorithm), and **MAB** (Multi-Armed Bandit) reinforcement learning (RL) decision-making algorithms, and separating the Guided Search agent into its own classes (`GuidedResourceAgent`, `GuidedMessageHandler`). It has **0 direct Git merge conflicts** with `master`.

---

## What does it add or remove compared to `master`?

- **Branch age and latest commits:**
  - Merge-base with `master`: `7fe1d3d` (**2026-03-02**, `Delete .github/workflows directory`).
  - Branch commits (`master..origin/aco-cbba-mab-apps`, 2 commits):
    - `6b7c607` — **2026-05-22** (`Integrated ACO, CBBA, MAB for applications, separated Guided thing to their own classes`)
    - `6684538` — **2026-05-22** (`Fixed Guided thing demo and added missing functions to RA classes`)
  - Approximately 7 months behind the latest `master` state (`6fdee6f`, 2026-12-14).
- **What does it add over `master`?**
  - **MAB (Multi-Armed Bandit) reinforcement learning layer (`rl/` + `MABLearningDecisionMaker`):** Introduces the `hu.u_szeged.inf.fog.simulator.rl` package (`MABTable`, `State`, `StateType`) and `MABLearningDecisionMaker`, which buckets applications by component count (`State`: `< 20` vs. `>= 20`) and dynamically selects between synchronous and asynchronous CBBA decision makers using a reward table (weighted normalized deployment time and message count) and pull counts (`pulls`).
  - **Application-level ACO optimization (`aco/`):** Extracts the former `workflow/aco` package into `hu.u_szeged.inf.fog.simulator.aco` (retaining the `*Workflow` classes for existing workflow demos) and adds application-oriented centralized (`CentralisedAntOptimiserApplication`) and decentralized (`DecentralisedAntApplication`, `DecentralisedAntOptimiserApplication`, `ClusterMessengerApplication`) ant colony optimizers along with `ClusterSorter`.
  - **Synchronous and asynchronous CBBA decision-making (`agent/decision/` + `CBBAResourceAgent`):** Full consensus-based bundle allocation implementation (`CBBABasedDecisionMaker`, `CBBAExecutor`, `AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`, `CBBAMessenger`, `CBBAResourceAgent`).
  - **Abstract `ResourceAgent` hierarchy and `DecisionMaker` layer:** Refactors `ResourceAgent` into an abstract base class with three specialized subclasses (`StandardResourceAgent`, `CBBAResourceAgent`, `GuidedResourceAgent` + `GuidedMessageHandler`), and moves offer generation and decision-making into the `DecisionMaker` hierarchy (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`, `MABLearningDecisionMaker`). Commit `6684538` also updated `AgentTestUNC.java` to instantiate `GuidedResourceAgent`.
  - **New runnable demos and minor extensions:** 3 new runnable agent demos (`ACOsTests`, `CBBAAgentTest`, `RLearningTest`), `AgentApplicationReader.appCount` counter, `NoiseSensor` shutdown flag (`shutDown`), and extensions to `SwarmAgent`, `Capacity`, `Deployment`, and `Submission`.
- **What does it remove or lack compared to `master`?**
  - **Missing `master` developments after 2026-03-02:** Lacks the decentralized Gossip and hierarchical Federated Learning co-simulation framework (`fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/run/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), the `commons-math3:3.6.1` dependency, the 2026 cross-platform fixes in `prediction` (`edc5224`), and the OpenStreetMap tile provider fix (PR #39).
  - **No new unit tests:** Adds 0 new JUnit test classes for the ACO/CBBA/MAB/DecisionMaker functionality.

---

## Technology and version differences

- **`simulator/pom.xml`:**
  - The branch **did not modify** `simulator/pom.xml` (remains **Java 11** with the same Maven plugins).
  - Compared to current `master`, two dependency differences exist due to the `7fe1d3d` merge-base: this branch still lists `org.apache.commons:commons-collections4:4.2` (unused by the branch's new code and later removed on `master`) and lacks `org.apache.commons:commons-math3:3.6.1` (added later on `master` for Gossip FL).
- **`executor/pom.xml`:** Identical to `master` (Java 11, Spring Boot MongoDB `2.5.6`).
- **`predictor-ui/` and `harness/`:** `harness/` (Python 3.12 / PyTorch) does not exist on this branch; `predictor-ui/scripts/requirements.txt` pins older Python package versions than `master`.
- **Impact on known `master` build/test issues:**
  - Does **not** affect or fix the `FeatureManagerTest` `NullPointerException` (`PredictionConfigurator.sqLiteManager is null`), the ~2022 Checkstyle warnings, or the two timing-sensitive DISSECT-CF timeout tests (`ParallelUsageTest`, `PowerMeterTest`).
  - Unlike the earlier `aco-for-applications` branch, `AgentTestUNC.java` is already updated to instantiate `GuidedResourceAgent`, so the abstract `ResourceAgent` compilation error is resolved here.

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

**Prerequisites:** **JDK 11+** and **Apache Maven 3.8+**.

> **Runtime note:** `ACOsTests.java`, `CBBAAgentTest.java`, and `RLearningTest.java` contain a hardcoded local developer path (`StandardResourceAgent.rankingScriptDir = "C:\\Users\\schwa\\Szakdolgozat\\swarm-deployment-main\\for_simulator"`), and `AgentTestUNC.java` contains `ForecasterManager.predictorScriptDir = "/home/markusa/..."`. Adjust these paths to your local environment if running with external ranking or forecasting scripts.

### Clone and checkout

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

### Build, test, and run branch demos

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

### Shutdown

- `ACOsTests`, `CBBAAgentTest`, `RLearningTest`, and `AgentTestUNC` are console-based discrete-event batch runs: they terminate automatically once the event queue is empty.
- To interrupt a running simulation on both Linux and Windows, press `Ctrl+C` (`SIGINT`).

---

## Affected and new files on this branch

Total of **48 affected files** (+4474 / -471 lines) compared to `master` (all under `simulator/src/main/java/`): **17 modified**, **6 renamed/moved**, and **25 newly created** files (0 deleted files).

### Modified existing files

- **Agent core classes, strategies, and urban noise (13 files):**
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
- **Existing demos and framework references (4 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RenewableWorkflowSimulation.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ScenarioBase.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/WorkflowSimulation.java`
- **Moved and renamed files (`workflow/aco/` → `aco/`, 6 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAnt.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/ClusterMessenger.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/Medoids.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/Medoids.java`

### Newly created files

- **Application-level ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`, 5 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserApplication.java`
- **Specialized agents and message handlers (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`, 4 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedMessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/StandardResourceAgent.java`
- **Decision-making, CBBA, and MAB subsystem (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/`, 10 files):**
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
- **MAB / Reinforcement Learning (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/`, 3 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/MABTable.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/State.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/rl/StateType.java`
- **New demos (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/`, 3 files):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ACOsTests.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/CBBAAgentTest.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RLearningTest.java`

---

## Relationships and overlaps with other branches

- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - **Direct predecessor — full supersession:** `aco-cbba-mab-apps` is the evolved successor to `aco-for-applications`, rebased onto a much newer `master` (`7fe1d3d`, 2026-03-02). It includes all ACO and CBBA features, adds **MAB reinforcement learning** (`rl/*`, `MABLearningDecisionMaker`, `RLearningTest`), moves `CBBAMessenger` into `agent/decision/`, replaces `StandardAgentTest` with `ACOsTests`, and **fixes** the compilation error in `aco-for-applications` (`AgentTestUNC.java` → `GuidedResourceAgent`).
- **`aco-cbba-mab-apps-refactor` (`aco-cbba-mab-apps-refactor_REPO_MAP_hu.md`):**
  - **Same-day (2026-05-22) parallel port:** `aco-cbba-mab-apps-refactor` ports the exact same ACO + CBBA + MAB integration onto the Java 17 `refactor` line (which deleted 170 non-agent files). By contrast, `aco-cbba-mab-apps` is its **non-destructive, `master`-compatible counterpart**, preserving the entire simulator (`fl/`, `workflow/`, `iot/`, `application/`, `prediction/`, `executor/`), the `*Workflow` ACO classes, and the `GuidedResourceAgent`/`GuidedMessageHandler` separation.
- **`master` (`master_REPO_MAP_hu.md`):**
  - Clean compatibility: this branch does not modify any file touched by `master` since the `7fe1d3d` merge-base.
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - No functional overlap, but structurally incompatible because `webadmin-refactor` moved `simulator/` to the repository root.
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`) and `gh-pages` (`gh-pages_REPO_MAP_hu.md`):**
  - No functional or file-level overlap.

---

## Redundant data and code duplication

- **Heavy demo code duplication (`demo/`):**
  - `ACOsTests.java` (617 lines), `CBBAAgentTest.java` (419 lines), `RLearningTest.java` (446 lines), and `AgentTestUNC.java` (~404 lines) are near-complete copies of each other: node, network, topology, and application setup is repeated four times, differing mainly in the instantiated `ResourceAgent` and `DecisionMaker`.
- **Parallel `*Workflow` and `*Application` ACO classes (`aco/`):**
  - `CentralisedAntOptimiserWorkflow` vs. `CentralisedAntOptimiserApplication`, `DecentralisedAntOptimiserWorkflow` vs. `DecentralisedAntOptimiserApplication`, `DecentralisedAntWorkflow` vs. `DecentralisedAntApplication`, and `ClusterMessengerWorkflow` vs. `ClusterMessengerApplication` duplicate pheromone and ant logic instead of sharing an abstract base class or generic interface.
- **Synchronous/asynchronous CBBA duplication (`agent/decision/`):**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` and `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` repeat substantial bundle-building, bidding, and consensus logic.
- **Tight coupling in the `DecisionMaker` base class:**
  - `DecisionMaker` exposes public `CBBAResourceAgent CBBASender` and `StandardResourceAgent standardSender` fields directly, breaking polymorphism.
- **Hardcoded local developer paths in demos:**
  - All three new demos contain the hardcoded local Windows path `"C:\\Users\\schwa\\Szakdolgozat\\swarm-deployment-main\\for_simulator"`.

---

## Expected merge conflicts

- **`origin/aco-cbba-mab-apps` → `master`:** Verified via `git merge-tree --write-tree master origin/aco-cbba-mab-apps` to produce **0 direct Git merge conflicts** — the merge completes cleanly.
- **Semantic and API-level risks to review during integration:**
  - **Abstract `ResourceAgent`:** Making `ResourceAgent` abstract breaks any external code or parallel branch that calls `new ResourceAgent(...)` directly.
  - **Narrowed `MessagingStrategy` signature:** `MessagingStrategy.filterAgents(...)` was narrowed from `ResourceAgent` to `GuidedResourceAgent`, breaking custom messaging strategies that operate on generic `ResourceAgent` instances.
  - **`workflow/aco/` → `aco/` package move:** Breaks any parallel branch or downstream code importing `hu.u_szeged.inf.fog.simulator.workflow.aco.*`.
  - **Behavioral change in `FirstFitAgentStrategy.java`:** Capacity checks changed from `<=` to `<` (`requiredCpu < capacity.cpu`, etc., with comment `//< is needed, not <=!`), which alters exact-fit allocations and should be verified against expected behavior.
  - **Conflicts with sibling branches:** Directly overlaps with `aco-for-applications` and `aco-cbba-mab-apps-refactor` since they implement the same feature set — only one branch (preferably this one) should be merged into `master`.

---

## Integration / Merge plan

1. **Use this branch as the primary candidate for integrating ACO + CBBA + MAB into `master`:**
   - Among the three related branches (`aco-for-applications`, `aco-cbba-mab-apps`, `aco-cbba-mab-apps-refactor`), `aco-cbba-mab-apps` is the only one that merges with **0 Git conflicts** while preserving all existing `master` modules (FL, Workflow, IoT, Prediction, Executor). Once merged, the outdated, non-compiling `aco-for-applications` branch can be retired.
2. **Pre-merge or immediate post-merge cleanup:**
   - Remove hardcoded developer paths (`C:\Users\schwa\...`, `/home/markusa/...`) from the demos in favor of environment variables or optional CLI arguments.
   - Verify the `FirstFitAgentStrategy.java` `<` vs. `<=` change to ensure no regressions for exact-fit allocations.
   - Keep `master`'s current `simulator/pom.xml` (`commons-math3:3.6.1`), since `commons-collections4` is unused.
3. **Reduce code duplication and architectural debt:**
   - Refactor `DecisionMaker`'s public `CBBASender` / `standardSender` fields into a type-safe generic (`DecisionMaker<T extends ResourceAgent>`) or shared `ResourceAgent` interface.
   - Extract shared logic into abstract base classes for `CBBAExecutor` / `AsyncCBBAExecutor`, `CBBABasedDecisionMaker` / `AsyncCBBABasedDecisionMaker`, and the `*Workflow` / `*Application` ACO pairs.
   - Consolidate the repeated simulation setup across `ACOsTests`, `CBBAAgentTest`, `RLearningTest`, and `AgentTestUNC` into a shared configurable runner or base class.
4. **Testing and verification:**
   - Add at least one JUnit smoke test each for centralized/decentralized ACO, synchronous/asynchronous CBBA, and `MABLearningDecisionMaker` / `MABTable`.
   - Run the full test suite (`mvn test -Dtest='!FeatureManagerTest'`), including `master`'s FL and workflow tests, to rule out regressions.
