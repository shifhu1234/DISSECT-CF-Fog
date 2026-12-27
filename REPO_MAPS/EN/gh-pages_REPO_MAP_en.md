# Branch: `gh-pages`

> **Status Summary:** `gh-pages` (remote ref: `origin/gh-pages`, latest commit: `12255a1`) is an **orphan documentation branch** with **no common Git ancestor (`merge-base`) with `master`**. It does not contain Java/Python simulator source code; instead, it hosts the project's **Jekyll (`just-the-docs`) GitHub Pages tutorial and documentation website** (`https://sed-inf-u-szeged.github.io/DISSECT-CF-Fog`) along with its GitHub Actions deployment workflow.

---

## What does it add or remove compared to `master`?

- **Branch age and recent commits (12 commits total):**
  - Initial commit: `a0fed61` — **2025-11-17** (`gh-pages branch init`).
  - Key milestones:
    - `822771e` — **2026-03-02** (`Website structure built`)
    - `a1a42b2` — **2026-03-02** (`Add GitHub Actions workflow for Jekyll deployment`)
    - `5dd9f4b` — **2026-03-31** (`Basics v1.0`)
    - `5655fa7` — **2026-05-06** (`reworked introduction, needs feedback`)
    - `8bcbced` — **2026-05-11** (`added structure for future expansion for modules, updated home page figure, added resources page to basics`)
    - `12255a1` — **2026-05-12** (`added utilities page, placeholders for extension, map and timeline images for iot and fog sim examples, have child pages shown at all time`)
  - Last updated ~7 months before the latest `master` commit (`6fdee6f`, 2026-12-14).
- **What does it add compared to `master`?**
  - **Interactive web documentation and tutorial portal (Jekyll + `just-the-docs`):** Structured, searchable tutorial site introducing `DISSECT-CF-Fog`.
  - **Completed core tutorials (`basics/`):** 8 detailed Markdown guides (`Introduction`, `Resources`, `Timed_Deferred`, `Repository`, `IaaS_Service`, `VM_ComputeTask`, `IoTSim`, `FogSim`), a landing page (`index.md`), environment setup guide (`setup.md`), and utilities overview (`utilities.md`: `AgentVisualiser`, `MapVisualiser`, `TimelineVisualiser`, `SimRandom`, `EnergyDataCollector`).
  - **Automated GitHub Pages CI/CD pipeline:** `.github/workflows/gh-pages.yaml` workflow to build and deploy the Jekyll site automatically.
  - **Visual assets and custom navigation:** Architecture diagram source (`assets/dissect_cf_fog_architecture.drawio`), 13 figures/screenshots (`assets/images/*`), and a custom JS script (`assets/js/expand-nav.js` + `_includes/head_custom.html`) to keep sidebar child pages expanded at all times.
  - **Extension scaffolding (placeholder pages):** 7 prepared module/extension sections (`blockchain`, `converter`, `executor`, `federated_learning`, `predictor`, `predictor_ui`, `smart_grid`).
- **What does it remove or lack compared to `master`?**
  - **Contains no simulator or application source code:** `simulator/`, `harness/`, `analysis/`, `scenarios/`, `tools/`, `artefacts/`, `executor/`, `predictor-ui/`, `webapp/`, `converter/`, and `REPRODUCE.md` do not exist on this branch (by design, as it is a dedicated GitHub Pages branch).
  - **Incomplete documentation sections:** All 7 module/extension sections are currently 1–2 sentence placeholder `index.md` files.
  - **Outdated details relative to current `master`:** `setup.md` still references the non-existent `hu.u_szeged.inf.fog.simulator.demo.IoTSimulation` class, omits the `master` `FeatureManagerTest` build workaround, and `federated_learning/` does not yet document the Gossip/hierarchical FL and Python PyTorch co-simulation framework.

---

## Technology and version differences

- **Completely different technology stack compared to `master` (Ruby/Jekyll; no Java/Maven/Python/Node.js):**
  - **Ruby:** `3.1` (configured in `.github/workflows/gh-pages.yaml` via `ruby/setup-ruby@v1`).
  - **Dependencies (`Gemfile`):**
    - `jekyll` `~> 4.4.1`
    - `just-the-docs` `0.12.0` (pinned theme version)
    - `logger`
    - `wdm` `>= 0.1.0` (Windows directory monitoring)
  - **CI/CD (`.github/workflows/gh-pages.yaml`):** `actions/checkout@v4`, `ruby/setup-ruby@v1`, `actions/upload-pages-artifact@v3`, `actions/deploy-pages@v4` (on `ubuntu-latest`).
  - **License difference:** The root `LICENSE` file on this branch is **MIT License (`Copyright (c) 2022 just-the-docs`)**, whereas `master` uses **GNU GPLv3**.
- **Impact on known `master` build/test issues:**
  - Does not touch the `master` Java/Maven build, so it neither fixes nor worsens the `FeatureManagerTest` NPE, the 2022 Checkstyle warnings, or the two flaky timeout tests (`ParallelUsageTest`, `PowerMeterTest`).

---

## Clone, Build, Run, Test, and Shutdown (Linux & Windows)

**Prerequisite:** **Ruby 3.1+** and **Bundler** (`gem install bundler`).

### Clone and checkout branch

**Linux (bash/zsh):**
```bash
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout gh-pages
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/shifhu1234/DISSECT-CF-Fog.git
cd DISSECT-CF-Fog
git checkout gh-pages
```

### Install dependencies, build, run locally, and verify

**Linux (bash/zsh):**
```bash
bundle install
bundle exec jekyll build -d _site
bundle exec jekyll serve
```

**Windows (PowerShell):**
```powershell
bundle install
bundle exec jekyll build -d _site
bundle exec jekyll serve
```

*(Once started, the local preview server is available at `http://localhost:4000/DISSECT-CF-Fog/`; `bundle exec jekyll build -d _site` verifies static site generation and Liquid/Markdown syntax, as there is no separate automated test suite on this branch.)*

### Shutdown

- Stop the local Jekyll preview server (`bundle exec jekyll serve`) on both Linux and Windows with `Ctrl+C` (`SIGINT`).

---

## Affected and new files on this branch

Because `gh-pages` is an orphan branch, all files have an independent history from `master`; 3 root paths share names with files on `master` (with completely different contents), while the remaining 40 files exist exclusively on `gh-pages`.

- **Modified existing files (shared root paths with `master`, completely different contents):**
  - `.gitignore` *(Jekyll/Bundler ignore rules)*
  - `LICENSE` *(MIT — `just-the-docs` template license instead of `master`'s GPLv3)*
  - `README.md` *(documentation site developer guide)*
- **Newly created files (40 files, exclusive to `gh-pages`):**
  - **Configuration, build, and CI/CD:**
    - `.github/workflows/gh-pages.yaml`
    - `Gemfile`
    - `_config.yml`
    - `_includes/head_custom.html`
    - `assets/js/expand-nav.js`
  - **Top-level documentation pages:**
    - `index.md`
    - `setup.md`
    - `utilities.md`
  - **Core tutorials (`basics/`):**
    - `basics/index.md`
    - `basics/Introduction.md`
    - `basics/Resources.md`
    - `basics/Timed_Deferred.md`
    - `basics/Repository.md`
    - `basics/IaaS_Service.md`
    - `basics/VM_ComputeTask.md`
    - `basics/IoTSim.md`
    - `basics/FogSim.md`
  - **Module and extension placeholders:**
    - `blockchain/index.md`
    - `converter/index.md`
    - `executor/index.md`
    - `federated_learning/index.md`
    - `predictor/index.md`
    - `predictor_ui/index.md`
    - `smart_grid/index.md`
  - **Diagrams and binary assets (`assets/`):**
    - `assets/dissect_cf_fog_architecture.drawio`
    - `assets/images/AgentVisualiser_example.png`
    - `assets/images/dcf-logo-min.png`
    - `assets/images/dcfarc.jpg`
    - `assets/images/events.jpg`
    - `assets/images/fog_sim_map.png`
    - `assets/images/fog_sim_timeline1.png`
    - `assets/images/fog_sim_timeline2.png`
    - `assets/images/fogtop.jpg`
    - `assets/images/home_architecture.png`
    - `assets/images/iaas.png`
    - `assets/images/iot.png`
    - `assets/images/iot_sim_map.png`
    - `assets/images/iot_sim_timeline.png`

---

## Relationships and overlaps with other branches

- **`master` (`master_REPO_MAP_hu.md`):**
  - No source-code overlap, but direct documentation links point to `master` files on GitHub (`simulator/.../demo/simple`, `util/*`, `fl/`).
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - Indirect link: `federated_learning/index.md` points to `master`'s `fl/` package (where `FL-Module` was already merged).
- **`webadmin-refactor` (`webadmin-refactor_REPO_MAP_hu.md`):**
  - No file overlap; `index.md` still links `Web Application` to the external `andrasmarkus/DISSECT-CF-Fog-WebApp` repository (matching `master`, not `webadmin-refactor`'s monorepo layout).
- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - No functional or file-level overlap.
- **Other remote branches:** `blockchain/index.md` explicitly links to the `feature/distributed-ledger` branch.

---

## Redundant data and code duplication

- **No code duplication:** Contains no `*V2` / `*Custom` copied classes or duplicated scripts.
- **Large unoptimized PNG assets in Git:**
  - `assets/images/iot_sim_map.png` (**~6.26 MB**) and `assets/images/fog_sim_map.png` (**~5.87 MB**) alone account for ~12.1 MB of the ~13.8 MB `assets/` directory; compressing them or converting to WebP/JPEG would substantially reduce repository size and page load times.
- **Documentation duplication and drift (`setup.md` vs. `master:simulator/README.md`):**
  - `setup.md` duplicates the CLI/setup instructions from `simulator/README.md`, including the outdated `IoTSimulation` class reference.
- **Minor configuration leftovers:**
  - `.gitignore` contains a stray `/simulator` entry (likely from local testing), and `Gemfile.lock` was deleted and gitignored (`de40d14`), reducing CI build reproducibility.
  - `LICENSE` still contains the `just-the-docs` template MIT license rather than the project's GPLv3 license.

---

## Expected merge conflicts

- A standard `git merge origin/gh-pages` into `master` **fails immediately** with `fatal: refusing to merge unrelated histories`, because the two branches share no common ancestor.
- Even with `--allow-unrelated-histories`, it would trigger **3 root-level `add/add` content conflicts**:
  1. `.gitignore`
  2. `LICENSE` (GPLv3 vs. MIT `just-the-docs`)
  3. `README.md` (project README vs. GitHub Pages README)
- In addition, merging directly into `master` would mix Jekyll site files (`_config.yml`, `Gemfile`, `index.md`, `basics/`, `assets/`) into the repository root, which is undesirable.

---

## Integration / Merge plan

1. **Do not merge directly into `master`'s root:** `gh-pages` is intentionally a standalone GitHub Pages documentation branch; keeping it as an orphan branch cleanly separates website assets and history from simulator source code.
2. **Alternative (if unified maintenance on `master` is preferred):**
   - Move the Jekyll site files (excluding root `.gitignore`, `LICENSE`, and `README.md`) into a dedicated `docs/` subdirectory on `master`.
   - Update `.github/workflows/gh-pages.yaml` to trigger on `master` changes under `docs/**` (`working-directory: docs`) and continue publishing via GitHub Actions (`deploy-pages@v4`), after which the separate `gh-pages` branch can be retired.
3. **Recommended cleanups for the `gh-pages` content (whether kept separate or moved under `docs/`):**
   - Compress or convert the two ~6 MB map screenshots (`assets/images/iot_sim_map.png`, `assets/images/fog_sim_map.png`) to WebP/JPEG.
   - Clarify `LICENSE` (align with the project's GPLv3 or document dual licensing for the theme) and remove the stray `/simulator` line from `.gitignore`.
   - Update `setup.md` with the correct demo class names (`IoTSimulationExample` / `FogSimulationExample`) and current `master` build notes, and progressively flesh out the 7 placeholder module pages.
