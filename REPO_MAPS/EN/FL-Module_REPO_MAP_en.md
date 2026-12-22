# Branch: `FL-Module`

> **Status Summary:** `FL-Module` (remote ref: `origin/FL-Module`, commit: `00a60fd`) is an **already-merged, obsolete (historical) branch**. It was merged into `master` on 2025-09-02 (`4583577`, PR #29), so it contains **0 unique commits** compared to `master` (`git log master..origin/FL-Module` is empty).

---

## What does it add or remove compared to `master`?

- **Branch age and latest commits:**
  - `00a60fd` — **2025-09-02** (`First working version of the FL Module`, author: `WilsonFernandoSZTE`).
  - Parent commit: `364895e` — **2025-08-06** (`Merge pull request #28 from sed-inf-u-szeged/fix-capacity-overflow`).
  - Merged into `master`: `4583577` — **2025-09-02** (`Merge pull request #29 from sed-inf-u-szeged/FL-Module`).
  - Relative to the latest `master` state (`6fdee6f`, 2026-12-14), this branch is **more than 15 months behind**.
- **What does it add beyond `master`?**
  - **Nothing.** Everything created on this branch is already part of `master` (and has since been extensively expanded there).
- **What did it originally introduce (historical role)?**
  - The initial prototype of the centralized Federated Learning (FL) module (`hu.u_szeged.inf.fog.simulator.fl` + `fl.demos`): a single central `FLAggregator` (FedAvg with synthetic sample-count weighting, server-side Gaussian DP, abstracted secure aggregation modeled as uplink overhead, DL/UL compression, round timeouts, and early aggregation), `FLOrchestrator`, `FLEdgeDevice`, event classes (`GlobalModelBroadcastEvent`, `LocalTrainingEvent`, `ParameterUploadEvent`, `RoundTimeoutEvent`, `EvaluationEvent`), and a basic demo (`FLSimulationExample`).
- **What is missing compared to `master`?**
  - **Does not compile standalone:** In commit `00a60fd`, 7 of the 10 FL files import `hu.u_szeged.inf.fog.simulator.util.SimRandom`, which does not exist on this branch yet, and `FLAggregator` invokes `ComputingAppliance(String id)`, which was only added later on `master`.
  - Lacks all post-September 2025 FL developments:
    - Subsequent centralized FL fixes and extensions (`bce25cc`, `SimRandom`, `EnergyDataCollectorFL`, `FLHolographicUseCase*`, `FLSimulationExample_S1`–`S4`, `LPDS_FL_*.xml`).
    - The entire decentralized Gossip FL and hierarchical FL subsystem (PR #37 `fl`, PR #40 `fix/flaggregator-merge`): `FLHierarchicalSupervisor`, `FLLearningSource`, `fl/gossip/*`, `fl/topology/*`, `fl/selection/*`, `fl/merge/*`, `fl/cosim/*`, `fl/cosim/trackb/*`, `fl/run/*`, `SplitMix64`, the `PhysicalMachine` native CPU compute entry point, and all FL unit/integration tests.
    - The Python PyTorch training harness (`harness/`), analysis pipeline (`analysis/`), YAML scenarios (`scenarios/`), campaign runner (`tools/run_campaign.sh`), reference artefacts (`artefacts/`), and `REPRODUCE.md`.
  - Also lacks non-FL `master` updates since September 2025: agent-based Simulated Annealing and forecaster worker pool (PR #33), cross-platform `prediction` module fixes (`edc5224`), and the OpenStreetMap tile provider fix (PR #39).

---

## Technology and version differences

- **`simulator/pom.xml`:**
  - Java version (`11`) and Maven plugin stack match `master`.
  - **Missing dependency compared to `master`:** `org.apache.commons:commons-math3:3.6.1` (added later on `master` for graph Laplacian $\lambda_2$ eigenvalue computation in Gossip FL).
- **`executor/pom.xml`:** Identical to `master`.
- **`predictor-ui/scripts/requirements.txt`:** Pins older Python package versions compared to `master` (7 package versions were updated later on `master`).
- **`harness/` (Python 3.12 / PyTorch):** Does not exist on this branch.
- **Impact on known `master` build/test issues:**
  - **Compilation failure (more severe than `master`'s issue):** The branch fails during the `compile` phase due to the missing `SimRandom` class and `ComputingAppliance(String)` constructor, so it cannot reach the test phase.
  - The root causes of `master`'s known `FeatureManagerTest` `NullPointerException` (`PredictionConfigurator.sqLiteManager is null`), the ~2022 Checkstyle warnings, and the two timing-sensitive DISSECT-CF tests (`ParallelUsageTest`, `PowerMeterTest`) are also present on this branch.

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

> **Warning:** Because `SimRandom` and `ComputingAppliance(String)` are missing on `FL-Module`, this branch **cannot be compiled directly**. Use `master` to run the working centralized (as well as gossip and hierarchical) FL simulations. The commands below show how to check out the branch and invoke `FLSimulationExample`.

### Clone and checkout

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

### Build, run, and test

*(On `FL-Module`, the Maven build fails with `cannot find symbol: class SimRandom` and `constructor ComputingAppliance(String)`; the runnable version is available on `master` after `git checkout master`.)*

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

### Shutdown

- `FLSimulationExample` is a console-based discrete-event batch run that terminates automatically once the event queue is exhausted.
- To interrupt it mid-run on both Linux and Windows, press `Ctrl+C` (`SIGINT`).

---

## Affected and new files on this branch

`git diff master...origin/FL-Module` is **empty** (the branch is fully contained in `master`). The list below reflects the files introduced by the branch's sole commit (`00a60fd`, relative to its parent `364895e`):

- **Modified existing files:**
  - *(None — commit `00a60fd` did not modify any existing files.)*
- **Newly created files (historical commit `00a60fd`, all now present and further evolved on `master`):**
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

## Relationships and overlaps with other branches

- Currently, only `master_REPO_MAP_hu.md` exists in `REPO_MAPS/HU/`; no other side-branch maps are available yet.
- **`master` branch:** 100% functional and historical overlap. `FL-Module` is the direct ancestor of the Federated Learning subsystem on `master` (merged via PR #29, then expanded in commit `bce25cc`, PR #37 from branch `fl`, and PR #40).

---

## Redundant data and code duplication

- Commit `00a60fd` itself is clean: it introduces no `*V2` / `*Custom` copied classes and no duplicated configuration or data files.
- **Repository-level redundancy:** The `origin/FL-Module` branch itself is completely redundant, as all of its code has already been integrated into `master`, and in its current frozen state it does not compile.

---

## Expected merge conflicts

- **`origin/FL-Module` → `master`:** **0 conflicts** — `git merge origin/FL-Module` outputs `Already up to date.`, since commit `00a60fd` is already in `master`'s history.
- **`master` → `FL-Module`:** Also **0 conflicts** — it would perform a clean fast-forward.

---

## Integration / Merge plan

1. **No merge required:** All contents of this branch were already merged into `master` (`4583577`, 2025-09-02), and every feature exists on `master` in an expanded, working, and tested form.
2. **Branch cleanup (archive and delete):**
   - If the very first FL prototype should be preserved as a historical reference, place a Git tag on commit `00a60fd` (e.g., `archive/fl-module-v1`).
   - Delete the stale remote branch (`git push origin --delete FL-Module`) so developers are not misled by an outdated, non-compiling branch.
3. **Future FL development:** Base all further Federated Learning work and experiments directly on `master`.
