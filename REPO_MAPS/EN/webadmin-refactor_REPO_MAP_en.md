# Branch: `webadmin-refactor`

> **Status summary:** `webadmin-refactor` (remote ref: `origin/webadmin-refactor`) is a **structurally divergent, currently broken development branch**. Its goal was to merge the external `DISSECT-CF-Fog-WebApp` into the monorepo, add user quota/runtime tracking and an admin UI, introduce Docker Compose deployment, and move the `simulator/` module to the repository root. However, its latest commit (`61713a2`, `Delete Modules directory`) accidentally deleted 17 critical files, leaving `modules/executor`, `modules/webapp`, and `modules/predictor-ui` unable to build or start as-is.

---

## What does it add or remove compared to `master`?

- **Branch age and latest commits:**
  - Merge-base with `master`: `f96b162` (**2024-10-02**, `fixing incorrect imports in the executor module`).
  - Branch-specific commits (`master..origin/webadmin-refactor`, 37 commits):
    - `f386295` — **2024-10-03** (`Move webapp from old repository`)
    - `00360ef` — **2025-05-09** (`Refactor: Put modules into a separate directory and make the simulator module the root module`)
    - `1601a4e` — **2025-06-29** (`Refactor project structure with updated simulator and predictor-ud code from master branch`)
    - `f7ddf73` — **2025-07-03** (`Fix install scripts and build issues`)
    - `4f45e78` — **2025-07-03** (`Add admin page`)
    - `a2bd22e` / `7506625` — **2025-11-05** (`Update docker image` / `Update lombok and properly configure compiler plugin with it`)
    - `61713a2` — **2026-04-01** (`Delete Modules directory`)
  - The branch lags ~8.5 months behind `master` (`6fdee6f`, 2026-12-14), and its core simulator code is a late-June 2025 snapshot (`1601a4e`).
- **What does it add compared to `master`?**
  - **Full WebApp integration (`modules/webapp/`):** Brings the previously external `DISSECT-CF-Fog-WebApp` (Node.js/Express backend + Angular 15 frontend + `util/` MongoDB seed scripts) directly into the repository instead of a link-only `webapp/README.md`.
  - **Web admin UI and user quota/runtime tracking:**
    - New Angular user-management admin page (`modules/webapp/frontend/src/app/core/user-management/user-management.component.{ts,html,css}`), wired into `app-routing.module.ts` and `sidenav-items.component.html`; removes the university input from the login page.
    - New MongoDB `User` entity in the executor (`modules/executor/.../dao/model/User.java`: `simulationsRun`, `maxSimulations`, `totalRuntime`, `maxRuntime`, `resetPeriod`, `lastReset`).
    - `SimulatorJobDao.saveSimulatorJobResult(...)` and `SimulatorJobExecutorService` now reset user counters after `resetPeriod` days and increment `simulationsRun` and `totalRuntime` after each completed simulation; `SimulatorJobResult` in the simulator core adds `getRuntime()`.
  - **Docker Compose and installer scripts:** `modules/docker-compose.yml` (4 services: `mongodb`, `node-backend`, `angular-frontend`, `spring-executor`), Dockerfiles (`modules/executor/Dockerfile`, `modules/webapp/Dockerfile`, `modules/webapp/frontend/Dockerfile`), startup scripts (`modules/executor/start.sh`, `modules/webapp/backend/start.sh`), and cross-platform build/install scripts (`modules/install.sh`, `modules/install.bat`, with optional portable Maven/Node.js downloads).
  - **Repository restructuring:** Flattens `simulator/` into the repository root (`pom.xml`, `src/`, merged `README.md`) and groups sub-modules under `modules/` (`converter`, `executor`, `predictor-ui`, `webapp`).
  - **Targeted simulator fixes and dependency upgrades:**
    - Fixes the `FeatureManagerTest` `NullPointerException` (`PredictionConfigurator.sqLiteManager = new SqLiteManager();`).
    - Updates `ToscaParserFull.java` for SnakeYAML 2.2 compatibility (`new LoaderOptions()`).
    - Upgrades `lombok` (`1.18.42`, `annotationProcessorPaths`), `snakeyaml` (`2.2`), and Jackson (`2.18.3`), and configures `spring-boot-maven-plugin` (`2.7.5`) `repackage` in the executor.
- **What does it remove or lack compared to `master`?**
  - **Breaking regression from the latest commit (`61713a2`, `Delete Modules directory`):** Due to Windows case-insensitivity, 17 files tracked under capitalized `Modules/` were deleted without lowercase `modules/` counterparts. As a result:
    - `SimulatorJobDataObject.java` is missing (imported by `SimulatorJobDao.java` → **`modules/executor` fails to compile**).
    - `auth-route.js` and `user-route.js` are missing (required by `modules/webapp/backend/server.js` → **Node.js backend crashes on startup with `MODULE_NOT_FOUND`**).
    - `modules/predictor-ui/scripts/error_metrics.py` and several Angular template/spec/asset files (`scenario.component.html`, `applications-dialog.component.{html,css}`, `Inter-ExtraLight.ttf`, `git-logo.png`) are missing.
  - **Docker `modules/executor/start.sh` path bug:** `Dockerfile` copies the JAR to `/usr/src/app/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar`, whereas `start.sh` tries to run `cp /usr/src/app/target/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar .` before launching Java.
  - **Missing `sqlite-jdbc` dependency in root `pom.xml`:** `org.xerial:sqlite-jdbc:3.49.1.0` (present on `master`) was removed from root `pom.xml`.
  - **Missing all `master` developments after June 2025:** No Federated Learning / decentralized Gossip FL framework (`fl/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), no `commons-math3:3.6.1`, no agent Guided Search / Simulated Annealing / `agent/forecast` (PR #33), no 2026 cross-platform `prediction` fixes (`edc5224`), and no OpenStreetMap tile-provider fix (PR #39).

---

## Technology and version differences

- **Root `pom.xml` (`simulator/pom.xml` on `master`):**
  - Java version remains **Java 11** (`<maven.compiler.release>11</maven.compiler.release>`).
  - **Upgraded dependencies:** `lombok` `1.18.30` → `1.18.42` (`provided` scope + `maven-compiler-plugin` `annotationProcessorPaths`), `snakeyaml` `1.32` → `2.2`, `jackson-core` / `jackson-databind` / `jackson-annotations` `2.12.3` → `2.18.3`.
  - **Missing dependencies vs. `master`:** `org.xerial:sqlite-jdbc:3.49.1.0` (removed) and `org.apache.commons:commons-math3:3.6.1` (added later on `master`).
  - **Maven plugin changes:** `maven-checkstyle-plugin` moved from `validate` to `package` phase; `maven-resources-plugin` `<filtering>` changed from `false` to `true`.
- **`modules/executor/pom.xml` (`executor/pom.xml` on `master`):**
  - `lombok` `1.18.26` → `1.18.42` + `maven-compiler-plugin:3.8.1` `annotationProcessorPaths`.
  - Adds `spring-boot-maven-plugin:2.7.5` (`repackage`, `mainClass`: `ExecutorApplication`).
  - `spring-boot-starter-data-mongodb` remains on EOL `2.5.6`; `application.properties` points to the Docker service (`mongodb://mongodb:27017/dissect`).
- **`modules/webapp/` (new module on this branch):**
  - **Backend:** Node.js (`Dockerfile`: EOL `node:14`), Express `^4.17.1`, `mongodb` `^3.7.3`, `bcryptjs`, `jsonwebtoken`, `sequelize`/`mysql2`, `nodemon`.
  - **Frontend:** Angular `^15.2.2` (TypeScript `~4.9.5`), Angular Material `^15.2.2`, Leaflet `^1.9.4`, JointJS `^3.6.5`, Chart.js `^2.9.4`, Cypress `^13.8.1`, Karma/Jasmine, Nginx (`nginx:alpine` Docker image).
- **`modules/executor/Dockerfile` & `modules/docker-compose.yml`:**
  - `openjdk:11.0.11-jre-slim`, `mongo:latest`, `node:14`, `nginx:alpine`.
- **`modules/predictor-ui/scripts/requirements.txt`:**
  - Older Python package versions than `master` (`numpy==1.24.3`, `pandas==2.0.3`, `scikit_learn==1.3.0`, `scipy==1.11.1`, `skforecast==0.9.1`, `statsmodels==0.14.0`, `tensorflow~=2.13.0`).
- **Impact on known `master` build/test issues:**
  - Commit `f7ddf73` **fixed** the `FeatureManagerTest` NPE (`PredictionConfigurator.sqLiteManager = new SqLiteManager()`), though omitting `sqlite-jdbc` from root `pom.xml` may cause runtime JDBC driver errors when opening SQLite connections.
  - Checkstyle warnings now run during `package` (`failOnViolation=false`); the two flaky timeout tests (`ParallelUsageTest`, `PowerMeterTest`) are unchanged.
  - Commit `61713a2` introduced new blocking compile/runtime errors in `modules/executor` and `modules/webapp`.

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

> **Warning:** The latest commit on `origin/webadmin-refactor` (`61713a2`) deleted `SimulatorJobDataObject.java`, `auth-route.js`, `user-route.js`, and 14 other files, so building `modules/executor` and starting the `modules/webapp` backend fail at `HEAD`. To run the full stack, restore those files from commit `7506625` (or check out `7506625`); the root simulator itself can still be built directly.

### Clone and checkout

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout webadmin-refactor
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout webadmin-refactor
```

### Build, test, and run the root simulator

*(On this branch, the simulator `pom.xml` is in the repository root rather than `simulator/`.)*

**Linux (bash/zsh):**
```bash
mvn clean install -Dcheckstyle.skip=true
mvn test
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.simple.FogSimulationExample
```

**Windows (PowerShell):**
```powershell
mvn clean install "-Dcheckstyle.skip=true"
mvn test
java -cp target/dissect-cf-fog-1.0.0-SNAPSHOT-jar-with-dependencies.jar hu.u_szeged.inf.fog.simulator.demo.simple.FogSimulationExample
```

### Install and start the full WebApp + Executor + MongoDB stack (Docker Compose)

**Linux (bash/zsh):**
```bash
cd modules
chmod +x install.sh
./install.sh
docker compose up --build -d
```

**Windows (PowerShell):**
```powershell
cd modules
.\install.bat
docker compose up --build -d
```

*(Once running, service ports are: Frontend `http://localhost:4200`, Backend API `http://localhost:3000`, Spring Executor `http://localhost:8080`, MongoDB `localhost:27017`.)*

### Shutdown

**Linux (bash/zsh):**
```bash
cd modules
docker compose down
```

**Windows (PowerShell):**
```powershell
cd modules
docker compose down
```

*(Standalone console simulations terminate automatically when the event queue drains, or can be interrupted with `Ctrl+C`.)*

---

## Affected and new files on this branch

### Modified existing files (and relocated/deleted files)

- **Repository-wide layout restructuring (`simulator/*` → root; other modules → `modules/*`):**
  - `simulator/pom.xml` → `pom.xml` *(modified: Lombok 1.18.42, SnakeYAML 2.2, Jackson 2.18.3, `sqlite-jdbc` removed, Checkstyle phase changed)*
  - `simulator/src/**` → `src/**` *(162+ relocated files, synced from a 2025-06-29 `master` snapshot)*
  - `README.md` *(merged with former `simulator/README.md`)*
  - `converter/README.md` → `modules/converter/README.md`
  - `executor/**` → `modules/executor/**`
  - `predictor-ui/**` → `modules/predictor-ui/**`
  - `webapp/README.md` *(deleted, replaced by full `modules/webapp/`)*
- **Key modified source files:**
  - `src/main/java/hu/u_szeged/inf/fog/simulator/util/result/SimulatorJobResult.java` *(added `getRuntime()` getter)*
  - `src/main/java/hu/u_szeged/inf/fog/simulator/util/tosca/ToscaParserFull.java` *(SnakeYAML 2.2 `LoaderOptions`)*
  - `src/test/java/hu/u_szeged/inf/fog/simulator/test/prediction/FeatureManagerTest.java` *(`SqLiteManager` initialization)*
  - `modules/executor/pom.xml` *(`spring-boot-maven-plugin`, Lombok `1.18.42`)*
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/dao/SimulatorJobDao.java` *(user quota reset and runtime/run-count increment)*
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/service/SimulatorJobExecutorService.java` *(updated `saveSimulatorJobResult` call)*
  - `modules/executor/src/main/resources/application.properties` *(Docker MongoDB URI)*
- **Files accidentally deleted in commit `61713a2` (17 files, e.g.):**
  - `Modules/executor/dao/model/SimulatorJobDataObject.java` (formerly `executor/src/main/java/.../SimulatorJobDataObject.java`)
  - `Modules/executor/README.md`
  - `Modules/webapp/backend/routes/auth-route.js`
  - `Modules/webapp/backend/routes/user-route.js`
  - `Modules/predictor-ui/scripts/error_metrics.py`
  - `Modules/predictor-ui/ui/src/app/pages/scenario/scenario.component.html`
  - `Modules/webapp/frontend/src/app/modules/configuration/applications-dialog/applications-dialog.component.{html,css}` *(plus 9 spec/config/asset files)*

### Newly created files

- **Root configuration:**
  - `.gitignore`
  - `.vscode/settings.json`
- **Docker and installation (`modules/`):**
  - `modules/docker-compose.yml`
  - `modules/install.sh`
  - `modules/install.bat`
  - `modules/executor/Dockerfile`
  - `modules/executor/start.sh`
- **Executor user model:**
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/dao/model/User.java`
- **Full WebApp module (`modules/webapp/`, ~250+ files):**
  - `modules/webapp/Dockerfile`, `modules/webapp/README.md`, `modules/webapp/package-lock.json`
  - `modules/webapp/backend/` (`server.js`, `package.json`, `start.sh`, `config/`, `middleware/`, `routes/configuration-route.js`, `routes/properties-route.js`, `services/`)
  - `modules/webapp/frontend/` (`Dockerfile`, `package.json`, `angular.json`, `cypress/`, `e2e/`, `src/app/...`)
  - **New admin UI component:**
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.ts`
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.html`
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.css`
  - `modules/webapp/util/` *(MongoDB seed scripts and `README.md`)*

---

## Relationships and overlaps with other branches

- **`master` (`master_REPO_MAP_hu.md`):**
  - Heavy structural overlap and divergence: `webadmin-refactor` reorganized the directory layout (`simulator/` → root, other modules → `modules/`) and manually copied a June 2025 snapshot of `simulator` and `predictor-ui` (`1601a4e`) instead of performing a Git merge.
  - Positive overlap: includes a fix for the `FeatureManagerTest` NPE still open on `master`, plus `snakeyaml`/`jackson`/`lombok` upgrades.
- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - No functional overlap (agent/ACO/CBBA vs. webapp/executor/Docker), but moving `simulator/` to root `src/` creates an indirect structural conflict with any branch developing under `simulator/src/`.
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - No functional overlap (`FL-Module` is an already-merged historical branch).
- **Note:** The repository also contains an unmapped `origin/refactor` branch, which may overlap structurally with this branch.

---

## Redundant data and code duplication

- **Manual snapshot copy instead of Git merge (`1601a4e`):** Copying `simulator` and `predictor-ui` from `master` into the new layout broke file rename history and created a diverging duplicate snapshot.
- **Stray and self-referential `npm` files (`modules/webapp/`):**
  - `modules/webapp/package-lock.json` is orphaned (no matching `modules/webapp/package.json`), alongside separate lockfiles in `backend/`, `frontend/`, and `util/`.
  - Both `modules/webapp/backend/package.json` (`"dissect-cf-fog-server": "file:"`) and `modules/webapp/frontend/package.json` (`"dissect-cf-fog-web-app": "file:"`) declare themselves as `file:` dependencies.
- **`Modules/` vs. `modules/` case-duplication artifact:** Mixed-case directory tracking led to the accidental deletion of 17 unique files in `61713a2`.
- **Committed IDE config:** `.vscode/settings.json` committed at repository root.
- No `*V2` / `*Custom` duplicated Java classes were added in the simulator core.

---

## Expected merge conflicts

Verified via `git merge-tree --write-tree master origin/webadmin-refactor`, a direct merge into `master` produces **83 Git conflicts**:

- **35 `file location` conflicts** (due to relocating `simulator/` → `src/` and `executor/`/`predictor-ui/` → `modules/`).
- **26 `modify/delete` conflicts** (files modified on `master` that were deleted from `simulator/` on this branch, e.g., `WorkflowSimulation.java`, `Prediction.java`, `PredictorLauncher.java`, `WorkflowExecutor.java`, `CentralisedAntOptimiser.java`, `IotWorkflowScheduler.java`, `MaxMinScheduler.java`, `prediction/settings/*.java`).
- **10 `content` conflicts** (`.gitignore`, `pom.xml`, `README.md`, `predictor-ui/scripts/application.py`, `predictor-ui/ui/main.js`, `preload.js`, `scenario.component.ts`, `electron.service.ts`, etc.).
- **7 `add/add` conflicts** and **5 `rename/rename` conflicts** (e.g., `VmTaskExample.java` and other `demo/simple/` files).

---

## Integration / Merge plan

1. **Do not perform a direct `git merge`:** Given the 83 structural conflicts, the need to preserve post-June-2025 `master` work, and the broken `61713a2` deletion, integrate via **selective porting / cherry-picking** onto `master`'s existing directory structure (`simulator/`, `executor/`, `webapp/`, `predictor-ui/`).
2. **Recover the 17 files deleted in `61713a2`:** Before porting, restore `SimulatorJobDataObject.java`, `auth-route.js`, `user-route.js`, `error_metrics.py`, and the deleted Angular files from commit `7506625` (`61713a2^`).
3. **Port simulator core improvements (`simulator/`):**
   - Port `SimulatorJobResult.getRuntime()`, the `FeatureManagerTest` `SqLiteManager` initialization fix, and the `ToscaParserFull` `LoaderOptions` update.
   - Port the `pom.xml` upgrades (`lombok:1.18.42` + `annotationProcessorPaths`, `snakeyaml:2.2`, `jackson:2.18.3`) while **keeping** `sqlite-jdbc:3.49.1.0` and `commons-math3:3.6.1` from `master`.
4. **Port executor enhancements (`executor/`):**
   - Port `User.java`, `SimulatorJobDao.java` (quota reset and runtime increment), `SimulatorJobExecutorService.java`, and the `spring-boot-maven-plugin` + `lombok` configuration in `executor/pom.xml`.
   - Keep `localhost` as the default in `application.properties` and override it in Docker Compose via `SPRING_DATA_MONGODB_URI`.
5. **Cleanly integrate the WebApp and Docker stack (`webapp/` + Docker):**
   - Place `modules/webapp/` (with restored routes and frontend files) under `webapp/`, removing the orphaned `webapp/package-lock.json` and self-referential `file:` entries.
   - Adapt `docker-compose.yml`, Dockerfiles, and `install.sh`/`install.bat` to `master`'s directory layout, fix the broken `cp /usr/src/app/target/...` line in `executor/start.sh`, and upgrade the EOL `node:14` base image where feasible.
   - Optionally introduce a root multi-module Maven parent `pom.xml` instead of flattening `simulator/` into the root.
6. **Verification:** Run `mvn test` in `simulator/` (now including `FeatureManagerTest`), `mvn clean package` in `executor/`, and a `docker compose up --build` smoke test covering the full web UI + executor + MongoDB flow.
