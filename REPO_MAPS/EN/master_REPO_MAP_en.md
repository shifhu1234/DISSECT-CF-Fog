# Base Branch (`master`) Overview

## What is this project?
**DISSECT-CF-Fog** is a discrete-event simulation framework for modelling and analysing the **Cloud-to-Thing (IoT–Fog–Cloud) continuum**, developed since 2016 by the IoT Cloud Research Group at the Department of Software Engineering, University of Szeged. Built on top of the [DISSECT-CF](https://github.com/kecskemeti/dissect-cf) IaaS cloud simulator, it enables the evaluation of offloading and resource allocation strategies, IoT workflow scheduling, device mobility, energy consumption (including renewable energy sources), real cloud provider pricing schemas (AWS, Azure, IBM), time-series load prediction, and — as introduced on the `master` branch — **decentralized (gossip), centralized, and hierarchical Federated Learning (FL) co-simulation** over explicit network topologies.

---

## Core Features and Modules

### Repository-Level Modules
| Module / Directory | Role |
| :--- | :--- |
| `simulator/` | Core of the project: standalone Java-based discrete-event IoT–Fog–Cloud and FL simulator. |
| `harness/` | Python (PyTorch) Pass-2 training harness and co-simulation worker (centralized, hierarchical, and gossip FL modes, dataset partitioning, signature generation, fidelity checks). |
| `analysis/` | Python analysis, calibration, statistics, Pareto, and figure generation scripts (`report.py`, `campaign.py`, `figures.py`, `stats.py`, `calibration.py`, `pareto.py`, `tid_gap.py`). |
| `scenarios/` | YAML scenario definitions for the FL experimental campaign (`V.yaml`, `S1.yaml`–`S6.yaml`, `S1_smoke.yaml`). |
| `tools/` | Campaign driver script (`run_campaign.sh`) for running the gated, resumable FL experimental campaign. |
| `artefacts/` | Reference measurement artefacts (`artefacts/paper/`) and fidelity diagnostic bundles (`artefacts/evidence/`) for reproducing published results. |
| `executor/` | Spring Boot background service that polls MongoDB/GridFS to load and execute simulation jobs created by the web application. |
| `predictor-ui/` | Electron + Angular desktop application (`ui/`) and Python ML/time-series forecasting scripts (`scripts/` — ARIMA, Holt-Winters, Linear Regression, Random Forest, SVR, LSTM). |
| `webapp/` | Pointer to the external Angular web application repository (`DISSECT-CF-Fog-WebApp`). |
| `converter/` | Pointer to the external CloudSim/iFogSim converter repository (`Convert-To-DISSECT-CF-Fog`). |

### Main Java Packages in `simulator/`
- **`hu.mta.sztaki.lpds.cloud.simulator.*`**: Embedded DISSECT-CF IaaS core engine (PM/VM schedulers, resource spreading, network nodes, repositories, power/energy modelling, event handling).
- **`hu.u_szeged.inf.fog.simulator.node`**: Fog/Cloud computing nodes (`ComputingAppliance`, `WorkflowComputingAppliance`, `RenewableWorkflowComputingAppliance`).
- **`hu.u_szeged.inf.fog.simulator.iot` (+ `mobility`, `strategy`)**: IoT devices (`Device`, `SmartDevice`, `EdgeDevice`), sensors, actuators, mobility models (Static, RandomWalk, Nomadic, GeoLocation), and device allocation strategies.
- **`hu.u_szeged.inf.fog.simulator.application` (+ `strategy`)**: IoT applications, `AppVm` lifecycle management, and application-level scheduling/offloading strategies (Pliant, PushUp, HoldDown, RuntimeAware, etc.).
- **`hu.u_szeged.inf.fog.simulator.fl` (+ `gossip`, `cosim`, `cosim.trackb`, `topology`, `selection`, `merge`, `run`, `demos`)**: Federated Learning framework — centralized (`FLOrchestrator`, `FLAggregator`), hierarchical (`FLHierarchicalSupervisor`), and decentralized gossip (`FLGossipOrchestrator`, `FLGossipNode`) training; topology and link-cost models (`FLTopology`, `GeoCostModel`, `Lambda2`); peer-selection policies (`CompositeScore`, `RandomK`, `DegreeBased`, etc.) and merge rules (`MetropolisHastings`, `DriftSuppressed`, etc.); trace-driven and live Python co-simulation (`Pass1Main`, `FLRealTrainingConnector`, `FLScenarioRunner`).
- **`hu.u_szeged.inf.fog.simulator.workflow` (+ `aco`, `scheduler`)**: Scientific and IoT workflow execution, centralized/decentralized Ant Colony Optimization (ACO), and schedulers (MaxMin, Renewable, IoT).
- **`hu.u_szeged.inf.fog.simulator.agent` (+ `agentstrategy`, `messagestrategy`, `forecast`, `urbannoise`)**: Agent-based resource discovery and bidding (`ResourceAgent`, `SwarmAgent`, `SimulatedAnnealing`, Flooding/GuidedSearch).
- **`hu.u_szeged.inf.fog.simulator.energyprovider`**: Renewable and fossil energy sources, battery and charging models (`Solar`, `Battery`, `FossilSource`).
- **`hu.u_szeged.inf.fog.simulator.provider`**: Cloud provider pricing and instance definitions (`AwsProvider`, `AzureProvider`, `IbmProvider`).
- **`hu.u_szeged.inf.fog.simulator.prediction`**: Time-series prediction subsystem with SQLite storage and external Python predictor launchers.
- **`hu.u_szeged.inf.fog.simulator.pliant`**: Fuzzy/Pliant decision-support functions.
- **`hu.u_szeged.inf.fog.simulator.util` (+ `xml`, `tosca`, `result`, `agent`)**: XML/TOSCA parsers, deterministic PRNG (`SimRandom`, `SplitMix64`), visualisers (`MapVisualiser`, `TimelineVisualiser`, `WorkflowGraphVisualiser`), and result aggregators.
- **`hu.u_szeged.inf.fog.simulator.demo` (+ `simple`)**: Runnable example simulations and reference scenarios.

---

## Technology Stack and Versions

### Codebase Age and Activity
- **Project inception (`inceptionYear`):** 2016.
- **Latest commits on `master`:**
  - `6fdee6f` — **2026-12-14** (`Add files via upload`)
  - `d83bce2` — **2026-12-07** (`Merge pull request #42 from sed-inf-u-szeged/docs/reproduce-not-preregistered`)
  - `83d9388` — **2026-12-02** (`Merge pull request #40 from sed-inf-u-szeged/fix/flaggregator-merge`)
- Actively maintained; the most recent major addition is the gossip FL co-simulation module and its Python training/analysis suite.

### 1. Core Simulator (`simulator/pom.xml`)
- **Language & Build:** Java 11 (`<maven.compiler.release>11</maven.compiler.release>`), Apache Maven (3.8+ / 3.9.x recommended).
- **Dependencies:**
  - `org.eclipse.collections:eclipse-collections` `11.1.0`
  - `org.apache.commons:commons-lang3` `3.8.1`
  - `org.apache.commons:commons-math3` `3.6.1` (graph Laplacian / $\lambda_2$ eigendecomposition)
  - `org.projectlombok:lombok` `1.18.30`
  - `org.xerial:sqlite-jdbc` `3.49.1.0`
  - `com.fasterxml.jackson.core:jackson-databind` `2.12.3`
  - `org.yaml:snakeyaml` `1.32`
  - `org.dom4j:dom4j` `2.1.3`
  - `javax.xml.bind:jaxb-api` `2.1`, `com.sun.xml.bind:jaxb-impl` `2.3.2`, `com.sun.xml.bind:jaxb-core` `2.3.0`
  - `com.vaadin.external.google:android-json` `0.0.20131108.vaadin1`
  - **Test:** `org.junit.jupiter:junit-jupiter-api` `5.9.0`
- **Maven Plugins:** `maven-compiler-plugin` `3.8.1`, `maven-surefire-plugin` `3.1.0`, `maven-javadoc-plugin` `3.5.0`, `maven-assembly-plugin` `3.5.0` (`jar-with-dependencies`), `maven-checkstyle-plugin` `3.2.1`, `maven-resources-plugin` `3.3.0`.
- **Optional Visualisation Python Packages (`simulator/src/main/resources/script/requirement.txt`):** `folium`, `pydotplus` (+ Graphviz v11 on Windows).

### 2. FL Learning Harness and Analysis (`harness/requirements.txt`)
- **Language:** Python 3.12 (plain CPU PyTorch, no external FL framework).
- **Dependencies:** `torch==2.12.1`, `torchvision==0.27.1`, `numpy==2.4.3`, `scipy==1.18.0`, `pandas==3.0.3`, `matplotlib==3.10.8`, `pytest==9.1.1`.

### 3. Executor (`executor/pom.xml`)
- **Language & Build:** Java 11, Maven.
- **Dependencies:** `dissect-cf-fog` `1.0.0-SNAPSHOT` (local JAR), `spring-boot-starter-data-mongodb` `2.5.6`, `lombok` `1.18.26` (`provided`).

### 4. Predictor UI (`predictor-ui/ui/package.json` & `predictor-ui/scripts/requirements.txt`)
- **Desktop / Frontend:** Electron `^25.2.0`, Angular `^16.1.0` (`@angular/cli` `~16.1.3`), TypeScript `~5.1.3`, RxJS `~7.8.0`, `chart.js` `^4.3.0`, `chartjs-plugin-annotation` `^3.0.1`, `sqlite3` `^5.1.7`, `python-shell` `^5.0.0`, Karma/Jasmine tests.
- **ML Python Scripts:** `tensorflow==2.21.0`, `scikit-learn==1.9.1`, `skforecast==0.25.0`, `statsmodels==0.15.0`, `numpy==2.5.3`, `pandas==2.3.3`, `scipy==1.18.1`.

---

## Runtime Environment and Prerequisites

- **Core simulator (required):**
  - **JDK 11+** (JDK 11–21 recommended) and **Apache Maven 3.8+** (3.9.x recommended).
- **Gossip FL co-simulation and campaign execution:**
  - **Python 3.12** with packages from `harness/requirements.txt` (PyTorch installed from the CPU index).
  - POSIX shell (`sh` — Linux/macOS or Git Bash / WSL on Windows) for `tools/run_campaign.sh`.
  - Optional environment variables: `PY=/path/to/python3.12`, `MVN=/path/to/mvn`.
- **Visualisation scripts (optional):**
  - Python 3.8+, `folium`, `pydotplus`, and **Graphviz** on Windows (for workflow DAG plotting).
- **Executor module (optional):**
  - Running **MongoDB** instance (`spring.data.mongodb.uri=mongodb://localhost/dissect`, configurable in `executor/src/main/resources/application.properties`).
- **Predictor UI module (optional):**
  - **Node.js / npm** for the Angular + Electron app, plus an isolated Python environment with `predictor-ui/scripts/requirements.txt` (communicates via SQLite).

---

## Build, Run, Test, and Shutdown

### 0. Setup (Clone and Branch Checkout)
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout master
```

### 1. Core Simulator (`simulator/`)
- **Compile and package (fat JAR):**
  > **Known build issue (verified on `master`):** Plain `mvn clean package` fails in the `test` phase due to `FeatureManagerTest` (1 `ERROR` out of 270 tests), preventing JAR packaging. Working package commands:

  **Linux (bash/zsh):**
  ```bash
  cd simulator
  # Run all other tests (excluding FeatureManagerTest):
  mvn clean package -Dtest='!FeatureManagerTest' -Dcheckstyle.skip=true

  # Skip tests for a fast package:
  mvn clean package -DskipTests -Dcheckstyle.skip=true
  ```

  **Windows (PowerShell):**
  ```powershell
  cd simulator
  # Run all other tests (excluding FeatureManagerTest):
  mvn clean package "-Dtest=!FeatureManagerTest" "-Dcheckstyle.skip=true"

  # Skip tests for a fast package:
  mvn clean package -DskipTests "-Dcheckstyle.skip=true"
  ```
- **Run tests:**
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
  *(Note: 39 test classes / 270 tests run; 267 pass, 2 skipped, 1 `ERROR` in `FeatureManagerTest.getFeaturesWithEnoughData` with `NullPointerException`. `ParallelUsageTest` and `PowerMeterTest` have tight wall-clock `@Timeout` limits and may fail intermittently under load.)*
- **Run a simulation from CLI (Linux and Windows):**
  ```bash
  java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.simple.FogSimulationExample
  ```
  *(For HTML map/timeline visualisation, install: `pip install -r src/main/resources/script/requirement.txt`, and optionally `sudo apt install graphviz` on Linux.)*
- **Generate Javadoc:**
  ```bash
  mvn javadoc:javadoc
  ```
- **Shutdown:** Simulations are batch console runs that exit automatically once the discrete event queue empties; interrupt manually with `Ctrl+C` (`SIGINT`).

### 2. FL Co-Simulation Campaign and Python Harness
- **Install Python dependencies:**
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
- **Run Python unit tests:**
  ```bash
  python -m pytest harness/   # On Linux: python3 -m pytest harness/
  ```
- **Run full or staged campaign (native on Linux; Git Bash / WSL on Windows):**
  ```bash
  sh tools/run_campaign.sh          # full campaign: prereg, V, S1-S6, report
  sh tools/run_campaign.sh V        # calibration cell + fidelity gate only
  sh tools/run_campaign.sh S1 S2    # selected scenarios
  ```
- **Regenerate report from reference artefacts (without re-simulating):**
  ```bash
  python analysis/report.py --results-root artefacts --campaign paper --scenario V --scenario S1 --scenario S2 --scenario S3 --scenario S4 --scenario S5
  ```
- **Shutdown:** Interruptible via `Ctrl+C`; `FLScenarioRunner` skips any cell that already has `pass3/run_metadata.json` on re-run.

### 3. Executor (`executor/`)
- **Build and run:**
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
- **Shutdown:** `Ctrl+C` (`SIGINT` / `SIGTERM`); Spring Boot cleanly shuts down MongoDB polling and connections.

### 4. Predictor UI (`predictor-ui/ui/`)
- **Build, run, and test (Linux and Windows):**
  ```bash
  cd predictor-ui/ui
  npm install
  npm run electron:build_and_run   # or for dev: npm start
  npm test
  ```
- **Shutdown:** Close the Electron window or press `Ctrl+C` in the terminal.

---

## Improvement and Upgrade Recommendations

1. **Upgrade outdated and vulnerable dependencies:**
   - `simulator/pom.xml`: `jackson-databind` (`2.12.3`), `snakeyaml` (`1.32` — CVE-2022-1471), `commons-lang3` (`3.8.1`), `dom4j` (`2.1.3`), and the 2013 `android-json` (`0.0.20131108.vaadin1`) are severely outdated. `android-json` can be replaced with Jackson (already a dependency), and the remaining libraries upgraded to current stable releases.
   - `simulator/pom.xml` mixed JAXB versions (`jaxb-api:2.1`, `jaxb-core:2.3.0`, `jaxb-impl:2.3.2`): align versions or migrate to Jakarta XML Binding 4.x.
   - `executor/pom.xml`: `spring-boot-starter-data-mongodb` `2.5.6` has been EOL since 2022; migrate to Spring Boot 3.x.
   - `predictor-ui/ui/package.json`: Angular `16.1` and Electron `25.2` are both EOL and should be upgraded for security and maintainability.
2. **Java LTS upgrade:**
   - Both `simulator` and `executor` target Java 11; upgrading to Java 17 or Java 21 LTS improves performance, unlocks modern language features, and enables Spring Boot 3 compatibility.
3. **Multi-module Maven and CI/CD:**
   - Missing root aggregator/parent `pom.xml`: `executor` requires a manual `mvn install:install-file` step and pins a different `lombok` version (`1.18.26` vs. `1.18.30`).
   - No `.github/workflows` CI pipeline exists; adding GitHub Actions for `mvn test`, `pytest harness/`, and Checkstyle would prevent broken tests from being merged.
4. **Fix verified build/test issues (`mvn clean package` findings):**
   - **Blocking test error:** `FeatureManagerTest.getFeaturesWithEnoughData` (`FeatureManagerTest.java:23`) throws `NullPointerException` because `PredictionConfigurator.sqLiteManager` is `null` at `FeatureManager.java:54`, even though its Javadoc states table creation should only occur when the database is enabled. Adding a null check (and proper test lifecycle setup) will unblock `mvn clean package`.
   - **Flaky timeout tests:** Legacy embedded DISSECT-CF tests `ParallelUsageTest.taskParallelismTest` (100 ms limit) and `PowerMeterTest.simpleConsumptionMonitoring` (400 ms limit) intermittently fail on Windows under light CPU load/JIT warmup; relax or decouple wall-clock `@Timeout` thresholds.
   - **Checkstyle warning flood:** `maven-checkstyle-plugin:3.2.1` emits **2,022 `[WARNING]`** messages during `validate` (missing Javadocs, wildcard imports, import order, indentation/whitespace, line length > 140, naming rules). Align `checkstyle_rules.xml` with the codebase or format the code so real warnings remain visible.
5. **Isolate / reconcile Python environments:**
   - `harness/requirements.txt` (`numpy==2.4.3`, `pandas==3.0.3`, `scipy==1.18.0`) conflicts with `predictor-ui/scripts/requirements.txt` (`numpy==2.5.3`, `pandas==2.3.3`, `scipy==1.18.1`). Manage them via separate virtual environments or `pyproject.toml`.
6. **Repository size and portability:**
   - `artefacts/` stores a large volume of generated CSV/JSON/PNG and `.xlsx` files directly in Git (Git LFS or Zenodo/GitHub Releases would keep clones lean).
   - `tools/run_campaign.sh` relies on POSIX `sh` and checks a hardcoded `tools/apache-maven-3.9.16` fallback; adding Maven Wrapper (`mvnw`) and a cross-platform Python driver would simplify Windows execution.
   - `simulator/README.md` references a non-existent `IoTSimulation` class in its CLI example (actual demo classes include `IoTSimulationExample`, `FogSimulationExample`, and `XMLSimulation`).

---

## Key Files and Entry Points

### Documentation and Configuration
- `README.md` — Main project overview and module index.
- `REPRODUCE.md` — Gossip FL campaign reproduction guide.
- `simulator/pom.xml` — Core simulator Maven build, dependencies, assembly, and checkstyle config.
- `executor/pom.xml` & `executor/src/main/resources/application.properties` — Spring Boot executor build and MongoDB config.
- `harness/requirements.txt` & `harness/pytest.ini` — PyTorch harness dependencies and pytest config.
- `predictor-ui/ui/package.json` & `predictor-ui/scripts/requirements.txt` — Electron/Angular and Python ML predictor configs.
- `scenarios/V.yaml`, `scenarios/S1.yaml`–`scenarios/S6.yaml`, `scenarios/S1_smoke.yaml` — FL experimental scenarios.
- `tools/run_campaign.sh` — Gated FL campaign driver script.

### Entry Points (`main` / CLI)
- **FL scenario runner:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/run/FLScenarioRunner.java`
- **FL Pass-1 trace generator:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/cosim/Pass1Main.java`
- **FL Python harness entry points:** `harness/run.py`, `harness/trackb_worker.py`, `harness/fidelity_check.py`
- **Analysis / report generators:** `analysis/report.py`, `analysis/campaign.py`
- **General simulator demos:** `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/demo/` (`XMLSimulation.java`, `WorkflowSimulation.java`, `IoTWorkflowSimulation.java`, `RenewableWorkflowSimulation.java`, `PredictionSimulation.java`, `AgentTestUNC.java`, `simple/*Example.java`, and `fl/demos/FL*Demo.java`)
- **Executor application:** `executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/ExecutorApplication.java`
- **Predictor UI Python entry point:** `predictor-ui/scripts/main.py`

### Core Domain Classes
- **Cloud/Fog nodes & IoT primitives:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/node/ComputingAppliance.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/iot/Device.java` (`SmartDevice.java`, `EdgeDevice.java`)
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/application/Application.java`
- **Federated Learning & Gossip co-simulation:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLOrchestrator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLAggregator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/FLHierarchicalSupervisor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/gossip/FLGossipOrchestrator.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/gossip/FLGossipNode.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/topology/FLTopology.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/fl/cosim/trackb/FLRealTrainingConnector.java`
- **Workflow & Agent modules:**
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/workflow/WorkflowExecutor.java`
  - `simulator/src/main/java/hu/u_szeged/inf/fog/simulator/agent/ResourceAgent.java`
- **Embedded DISSECT-CF base classes:** `simulator/src/main/java/hu/mta/sztaki/lpds/cloud/simulator/Timed.java` and `iaas/IaaSService.java`
