# Branch: `aco-for-applications`

---

## What does it add or remove compared to `master`?

- **Branch age and latest commits:**
  - Merge-base with `master`: `a8fce7c` (**2025-11-18**, `Implement per-device prediction pipeline`).
  - Branch commits (`master..origin/aco-for-applications`, 5 commits):
    - `e99fad2` — **2025-10-15** (`initial version of the centralized aco for applications`)
    - `a55f402` — **2025-11-20** (`finished ACOs, CBBAs`)
    - `c6db7d3` — **2025-11-20** (`Merge branch 'master' into aco-for-applications`)
    - `57260c8` — **2026-01-06** (`Merged with Guided Search`)
    - `09b2d81` — **2026-01-06** (`Fixing some conflicts`)
  - The branch is ~11 months behind the latest `master` state (`6fdee6f`, 2026-12-14).
- **What does it add beyond `master`?**
  - **Application-level ACO (Ant Colony Optimization) resource allocation and clustering:** Promotes and generalizes the former `workflow/aco` package into `hu.u_szeged.inf.fog.simulator.aco`, introducing application-oriented centralized (`CentralisedAntOptimiserApplication`) and decentralized (`DecentralisedAntOptimiserApplication`, `DecentralisedAntApplication`, `ClusterMessengerApplication`) ACO optimizers along with a bandwidth-, latency-, and price-aware `ClusterSorter`.
  - **CBBA (Consensus-Based Bundle Algorithm) decision-making:** Synchronous (`CBBABasedDecisionMaker`, `CBBAExecutor`) and asynchronous (`AsyncCBBABasedDecisionMaker`, `AsyncCBBAExecutor`) consensus-based bundle allocation with a dedicated messenger (`CBBAMessenger`) and agent (`CBBAResourceAgent`).
  - **Abstract `ResourceAgent` hierarchy and `DecisionMaker` layer:** Refactors `ResourceAgent` into an abstract base class with three specialized subclasses (`StandardResourceAgent`, `CBBAResourceAgent`, `GuidedResourceAgent` + `GuidedMessageHandler`), delegating offer generation and allocation decisions to `hu.u_szeged.inf.fog.simulator.agent.decision.DecisionMaker` (`BroadcastBasedDecisionMaker`, `CentralizedAntBasedDecisionMaker`, `DecentralizedAntBasedDecisionMaker`, `CBBABasedDecisionMaker`, `AsyncCBBABasedDecisionMaker`).
  - **New runnable agent demos:** `StandardAgentTest` (for broadcast / ACO decision makers) and `CBBAAgentTest` (for synchronous / asynchronous CBBA).
- **What is missing or broken compared to `master`?**
  - **Compilation error on this branch:** After making `ResourceAgent` abstract, the Guided Search merge (`57260c8`) left `AgentTestUNC.java` instantiating `new ResourceAgent(...)` directly in 10 places (instead of `GuidedResourceAgent`), so the project does not compile out of the box on this branch.
  - Missing all post-November 2025 `master` developments:
    - The `agent/forecast` subsystem (`ForecasterManager`, `ForecasterWorker`).
    - The entire extended Federated Learning and decentralized Gossip FL framework (`fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/run/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`).
    - 2026 cross-platform fixes to the `prediction` module (`edc5224`) and the OpenStreetMap tile provider fix (PR #39).
  - **No new unit tests:** Adds 0 JUnit test classes for the new ACO/CBBA/DecisionMaker functionality.

---

## Technology and version differences

- **`simulator/pom.xml`:** Unchanged since the merge-base (`a8fce7c`, Java 11, Maven). Compared to `master`, it lacks `org.apache.commons:commons-math3:3.6.1` (added later on `master` for Gossip FL).
- **`executor/pom.xml`:** Identical to `master`.
- **`predictor-ui/` and `harness/`:** `harness/` does not exist on this branch; `predictor-ui/scripts/requirements.txt` pins older Python package versions than `master`.
- **Impact on known `master` build/test issues:**
  - Does not affect or fix `FeatureManagerTest`'s `NullPointerException`, the Checkstyle warnings, or the two flaky DISSECT-CF timeout tests (`ParallelUsageTest`, `PowerMeterTest`).
  - Introduces an **additional compilation failure** (`AgentTestUNC.java` instantiating abstract `ResourceAgent`) that blocks `mvn compile` / `mvn package`.

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

> **Warning:** On `origin/aco-for-applications`, `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java` fails to compile (`ResourceAgent is abstract; cannot be instantiated`). Before building, replace `new ResourceAgent(...)` calls in `AgentTestUNC.java` with `new GuidedResourceAgent(...)` (or exclude the file from compilation).

### Clone and checkout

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

### Build, test, and run branch demos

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

### Shutdown

- `StandardAgentTest` and `CBBAAgentTest` are console-based discrete-event batch runs that exit automatically once the event queue is empty.
- To interrupt them mid-run on both Linux and Windows, press `Ctrl+C` (`SIGINT`).

---

## Affected and new files on this branch

### Modified, moved, and deleted existing files

- **Modified existing files:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/AgentApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Capacity.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Deployment.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/MessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/Submission.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/AgentTestUNC.java` *(brought in by the Guided Search merge; matches `master`)*
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/RenewableWorkflowSimulation.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/ScenarioBase.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/WorkflowSimulation.java`
- **Moved and renamed files (`workflow/aco/` → `aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAnt.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/CentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/ClusterMessenger.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAnt.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/DecentralisedAntOptimiser.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserWorkflow.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/aco/Medoids.java` → `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/Medoids.java`
- **Deleted legacy files (also removed on `master` in PR #33):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/AgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/strategy/FirstFitAgentStrategy.java`

### Newly created files

- **Application-level ACO (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/CentralisedAntOptimiserApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterMessengerApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/ClusterSorter.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntApplication.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/aco/DecentralisedAntOptimiserApplication.java`
- **Specialized agents and message handlers (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAMessenger.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/CBBAResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedMessageHandler.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/GuidedResourceAgent.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/StandardResourceAgent.java`
- **Decision-making and CBBA subsystem (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/AsyncCBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/BroadcastBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBABasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CBBAExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/CentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecentralizedAntBasedDecisionMaker.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/decision/DecisionMaker.java`
- **New demos (`simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/`):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/CBBAAgentTest.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/StandardAgentTest.java`
- **Files brought in by the Guided Search merge (also present on `master` since PR #33, with partially diverging contents):**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/AgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/DirectMappingAgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/FirstFitAgentStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/agentstrategy/SimulatedAnnealing.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/FloodingMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/GuidedSearchMessagingStrategy.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/MessagingStrategy.java`

---

## Relationships and overlaps with other branches

- **`master` (`master_REPO_MAP_hu.md`):**
  - Heavy structural overlap in `agent/` (PR #33 `feature-guided-branch2` / Guided Search & Simulated Annealing) and `workflow/aco/`. Both branches independently pulled in Guided Search, but with incompatible `ResourceAgent` architectures (`master` keeps `ResourceAgent` concrete, whereas this branch makes it abstract).
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - No functional or file-level overlap (`FL-Module` only touched `fl/` and is already merged into `master`).
- **Note on other repository branches:** Remote branches `aco-cbba-mab-apps` and `aco-cbba-mab-apps-refactor` also exist in the repository and are likely direct continuations/overlaps of this branch (to be mapped separately).

---

## Redundant data and code duplication

- **Extensive demo duplication (~80%+ overlap):**
  - `CBBAAgentTest.java` (375 lines) and `StandardAgentTest.java` (362 lines) are near-identical copy-paste variants of each other and of `AgentTestUNC.java` (404 lines), differing by only ~69 lines between the two new demos (primarily the instantiated agent class and `DecisionMaker`).
- **Parallel `*Workflow` / `*Application` ACO classes:**
  - `CentralisedAntOptimiserWorkflow` vs. `CentralisedAntOptimiserApplication`, `DecentralisedAntOptimiserWorkflow` vs. `DecentralisedAntOptimiserApplication`, `DecentralisedAntWorkflow` vs. `DecentralisedAntApplication`, and `ClusterMessengerWorkflow` vs. `ClusterMessengerApplication` duplicate core pheromone/ant mechanics instead of sharing an abstract base or generic interface.
- **Synchronous/asynchronous CBBA duplication:**
  - `CBBAExecutor` vs. `AsyncCBBAExecutor` and `CBBABasedDecisionMaker` vs. `AsyncCBBABasedDecisionMaker` duplicate significant bundle-building and messaging logic.
- **Tight coupling in `DecisionMaker`:**
  - `DecisionMaker` exposes concrete public fields `CBBAResourceAgent CBBASender` and `StandardResourceAgent standardSender`, breaking polymorphism.

---

## Expected merge conflicts

A `git merge-tree` dry run against `master` identifies **6 direct Git merge conflicts**:

- **Content conflicts:**
  1. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/AgentApplication.java`
  2. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/MessageHandler.java`
  3. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
- **`add/add` conflicts (independently introduced on both branches via Guided Search):**
  4. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/FloodingMessagingStrategy.java`
  5. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/GuidedSearchMessagingStrategy.java`
  6. `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/messagestrategy/MessagingStrategy.java`
- **Additional semantic / compile-time risks:**
  - Making `ResourceAgent` abstract breaks `AgentTestUNC.java` (and any parallel branch instantiating `new ResourceAgent(...)`).
  - Moving `workflow/aco` → `aco` breaks any parallel branch importing `hu.u_szeged.inf.fog.simulator.workflow.aco.*`.

---

## Integration / Merge plan

1. **Resolve conflicts on top of current `master`:**
   - For the `messagestrategy/*` `add/add` conflicts, reconcile `master`'s post-PR #33 fixes (including `ForecasterManager` / `SwarmAgent` compatibility) with `aco-for-applications`'s abstract `ResourceAgent` / `GuidedResourceAgent` types.
   - In `AgentApplication.java`, `MessageHandler.java`, and `ResourceAgent.java`, preserve `master`'s `forecast` integration alongside `DecisionMaker`-based extensibility.
2. **Fix the immediate compilation error:**
   - Update `new ResourceAgent(...)` calls in `AgentTestUNC.java` to `new GuidedResourceAgent(...)` (or keep `ResourceAgent` backward-compatible).
3. **Eliminate duplication before/during merge:**
   - Extract the shared urban-noise simulation setup from `CBBAAgentTest`, `StandardAgentTest`, and `AgentTestUNC` into a single parameterized scenario base/runner where the agent and `DecisionMaker` implementations are injected.
   - Replace `DecisionMaker`'s concrete `CBBASender` / `standardSender` fields with a generic or polymorphic `ResourceAgent` reference.
   - Factor common ACO pheromone/ant logic out of `*Workflow` / `*Application` pairs and shared bundle/consensus logic out of `CBBAExecutor` / `AsyncCBBAExecutor`.
4. **Verification and branch superseding check:**
   - Add at least minimal smoke JUnit tests for ACO (`StandardAgentTest`) and CBBA (`CBBAAgentTest`) flows, and run `mvn test -Dtest='!FeatureManagerTest'` to verify no regressions.
   - Since `aco-cbba-mab-apps` and `aco-cbba-mab-apps-refactor` exist in the repository and likely supersede this branch, evaluate them first and integrate the latest refactored lineage rather than merging `aco-for-applications` in isolation.
