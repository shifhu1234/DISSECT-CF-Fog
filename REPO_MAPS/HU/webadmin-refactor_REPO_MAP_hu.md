# Ág: `webadmin-refactor`

> **Állapot-összefoglaló:** A `webadmin-refactor` (remote referencia: `origin/webadmin-refactor`) egy **erősen eltérő könyvtárstruktúrájú, részben sérült fejlesztői ág**. Célja a külső `DISSECT-CF-Fog-WebApp` beolvasztása, a felhasználói kvóta-/futásidő-kezelés és admin felület kialakítása, a Docker Compose alapú telepítés, valamint a `simulator/` modul gyökérbe mozgatása volt. Az utolsó commit (`61713a2`, `Delete Modules directory`) azonban 17 kritikus fájlt törölt, ami miatt az `executor`, a `webapp` és a `predictor-ui` modul jelenlegi állapotában nem fordul / nem indul el.

---

## Mivel tud többet vagy kevesebbet a fő ágnál?

- **Ág kora és utolsó commitok:**
  - Merge-base a `master`-rel: `f96b162` (**2024-10-02**, `fixing incorrect imports in the executor module`).
  - Saját commitok (`master..origin/webadmin-refactor`, 37 db):
    - `f386295` — **2024-10-03** (`Move webapp from old repository`)
    - `00360ef` — **2025-05-09** (`Refactor: Put modules into a separate directory and make the simulator module the root module`)
    - `1601a4e` — **2025-06-29** (`Refactor project structure with updated simulator and predictor-ud code from master branch`)
    - `f7ddf73` — **2025-07-03** (`Fix install scripts and build issues`)
    - `4f45e78` — **2025-07-03** (`Add admin page`)
    - `a2bd22e` / `7506625` — **2025-11-05** (`Update docker image` / `Update lombok and properly configure compiler plugin with it`)
    - `61713a2` — **2026-04-01** (`Delete Modules directory`)
  - Az ág ~8,5 hónappal elmarad a `master` utolsó állapotától (`6fdee6f`, 2026-12-14), a szimulátor magkódja pedig 2025. június végi (`1601a4e`) pillanatfelvételen áll.
- **Mivel tud többet a `master`-nél?**
  - **Teljes WebApp integráció (`modules/webapp/`):** A `master`-en csak külső linkként (`webapp/README.md`) szereplő `DISSECT-CF-Fog-WebApp` (Node.js/Express backend + Angular 15 frontend + `util/` MongoDB inicializáló szkriptek) közvetlenül a repóba került.
  - **Webes admin felület és felhasználói kvóta-/futásidő-követés:**
    - Új Angular felhasználókezelő oldal (`modules/webapp/frontend/src/app/core/user-management/user-management.component.{ts,html,css}`), bekötve az `app-routing.module.ts` és `sidenav-items.component.html` fájlokba; az egyetemi mező kikerült a bejelentkezésből.
    - Új `User` MongoDB entitás az executorban (`modules/executor/.../dao/model/User.java`: `simulationsRun`, `maxSimulations`, `totalRuntime`, `maxRuntime`, `resetPeriod`, `lastReset`).
    - A `SimulatorJobDao.saveSimulatorJobResult(...)` és `SimulatorJobExecutorService` minden sikeres szimuláció után frissíti a felhasználó futtatási számlálóját és összfutásidejét, illetve a `resetPeriod` lejárta után nullázza azokat; ehhez a szimulátor `SimulatorJobResult` osztálya megkapta a `getRuntime()` gettert.
  - **Docker Compose és telepítő szkriptek:** `modules/docker-compose.yml` (4 szolgáltatás: `mongodb`, `node-backend`, `angular-frontend`, `spring-executor`), Dockerfájlok (`modules/executor/Dockerfile`, `modules/webapp/Dockerfile`, `modules/webapp/frontend/Dockerfile`), indító szkriptek (`modules/executor/start.sh`, `modules/webapp/backend/start.sh`) és cross-platform build/telepítő szkriptek (`modules/install.sh`, `modules/install.bat`, opcionális hordozható Maven/Node.js letöltéssel).
  - **Könyvtárstruktúra átalakítása:** A `simulator/` modul a repó gyökerébe került (`pom.xml`, `src/`, összevont `README.md`), a kiegészítő modulok pedig a `modules/` mappába (`converter`, `executor`, `predictor-ui`, `webapp`).
  - **Célzott szimulátor-javítások és függőségfrissítések:**
    - A `FeatureManagerTest` `NullPointerException` hibáját javítja (`PredictionConfigurator.sqLiteManager = new SqLiteManager();`).
    - A `ToscaParserFull.java` kompatibilis lett a SnakeYAML 2.2 API-val (`new LoaderOptions()`).
    - Frissített `lombok` (`1.18.42`, `annotationProcessorPaths`), `snakeyaml` (`2.2`) és Jackson (`2.18.3`), valamint `spring-boot-maven-plugin` (`2.7.5`) `repackage` konfiguráció az executorban.
- **Mivel tud kevesebbet a `master`-nél?**
  - **Súlyos hiba az utolsó commitból (`61713a2`, `Delete Modules directory`):** A Windows-os kis-/nagybetű-érzéketlenség miatt `Modules/` néven nyilvántartott 17 fájlt törölték anélkül, hogy kisbetűs `modules/` megfelelőjük létezne. Emiatt:
    - Hiányzik a `SimulatorJobDataObject.java` (a `SimulatorJobDao.java` importálja → **a `modules/executor` nem fordul le**).
    - Hiányzik az `auth-route.js` és a `user-route.js` (a `modules/webapp/backend/server.js` betölti őket → **a Node.js backend induláskor `MODULE_NOT_FOUND` hibával leáll**).
    - Hiányzik a `modules/predictor-ui/scripts/error_metrics.py`, valamint több Angular sablon/teszt/asset fájl (`scenario.component.html`, `applications-dialog.component.{html,css}`, `Inter-ExtraLight.ttf`, `git-logo.png`).
  - **Docker `modules/executor/start.sh` útvonalhiba:** A `Dockerfile` a JAR-t `/usr/src/app/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar` helyre másolja, de a `start.sh` a `/usr/src/app/target/dissect-cf-fog-executor-1.0.0-SNAPSHOT.jar` fájlt próbálja átmásolni indítás előtt.
  - **Hiányzó `sqlite-jdbc` függőség a gyökér `pom.xml`-ben:** A `master`-en meglévő `org.xerial:sqlite-jdbc:3.49.1.0` kimaradt a gyökér `pom.xml`-ből.
  - **Hiányoznak a `master` 2025. június utáni fejlesztései:** A teljes Federated Learning és decentralizált Gossip FL keretrendszer (`fl/*`, `harness/`, `analysis/`, `scenarios/`, `tools/run_campaign.sh`, `artefacts/`, `REPRODUCE.md`), a `commons-math3:3.6.1`, az ágens-alapú Guided Search / Simulated Annealing / `agent/forecast` (PR #33), a `prediction` modul 2026-os cross-platform javításai (`edc5224`) és az OpenStreetMap tile-javítás (PR #39).

---

## Technológiai és verzióeltérések

- **Gyökér `pom.xml` (a `master`-en `simulator/pom.xml`):**
  - Java verzió marad **Java 11** (`<maven.compiler.release>11</maven.compiler.release>`).
  - **Frissített függőségek:** `lombok` `1.18.30` → `1.18.42` (`provided` scope + `maven-compiler-plugin` `annotationProcessorPaths`), `snakeyaml` `1.32` → `2.2`, `jackson-core` / `jackson-databind` / `jackson-annotations` `2.12.3` → `2.18.3`.
  - **Hiányzó függőségek a `master`-hez képest:** `org.xerial:sqlite-jdbc:3.49.1.0` (eltávolítva) és `org.apache.commons:commons-math3:3.6.1` (később került a `master`-be).
  - **Maven plugin változások:** `maven-checkstyle-plugin` `validate` → `package` fázisba mozgatva; `maven-resources-plugin` `<filtering>` `false` → `true`.
- **`modules/executor/pom.xml` (a `master`-en `executor/pom.xml`):**
  - `lombok` `1.18.26` → `1.18.42` + `maven-compiler-plugin:3.8.1` `annotationProcessorPaths`.
  - Hozzáadva a `spring-boot-maven-plugin:2.7.5` (`repackage`, `mainClass`: `ExecutorApplication`).
  - A `spring-boot-starter-data-mongodb` marad az elavult `2.5.6`; az `application.properties` a Docker hálózatra mutat (`mongodb://mongodb:27017/dissect`).
- **`modules/webapp/` (új modul ezen az ágon):**
  - **Backend:** Node.js (`Dockerfile`: elavult `node:14`), Express `^4.17.1`, `mongodb` `^3.7.3`, `bcryptjs`, `jsonwebtoken`, `sequelize`/`mysql2`, `nodemon`.
  - **Frontend:** Angular `^15.2.2` (TypeScript `~4.9.5`), Angular Material `^15.2.2`, Leaflet `^1.9.4`, JointJS `^3.6.5`, Chart.js `^2.9.4`, Cypress `^13.8.1`, Karma/Jasmine, Nginx (`nginx:alpine` Docker image).
- **`modules/executor/Dockerfile` & `modules/docker-compose.yml`:**
  - `openjdk:11.0.11-jre-slim`, `mongo:latest`, `node:14`, `nginx:alpine`.
- **`modules/predictor-ui/scripts/requirements.txt`:**
  - Régebbi Python csomagverziók a `master`-hez képest (`numpy==1.24.3`, `pandas==2.0.3`, `scikit_learn==1.3.0`, `scipy==1.11.1`, `skforecast==0.9.1`, `statsmodels==0.14.0`, `tensorflow~=2.13.0`).
- **Hatás a `master` ismert build/teszt hibáira:**
  - A `FeatureManagerTest` NPE hibát a `f7ddf73` commit **javította** (`PredictionConfigurator.sqLiteManager = new SqLiteManager()`), azonban a gyökér `pom.xml`-ből hiányzó `sqlite-jdbc` futásidejű JDBC hibát okozhat SQLite kapcsolat nyitásakor.
  - A Checkstyle figyelmeztetések csak `package` fázisban futnak (`failOnViolation=false`), a két flaky timeout teszt (`ParallelUsageTest`, `PowerMeterTest`) változatlan.
  - A `61713a2` commit új, blokkoló fordítási/futásidejű hibát vezetett be a `modules/executor` és `modules/webapp` modulokban.

---

## Klónozás, indítás, tesztelés és leállítás (Linux és Windows)

> **Figyelmeztetés:** Az `origin/webadmin-refactor` legutolsó commitja (`61713a2`) törölte a `SimulatorJobDataObject.java`, `auth-route.js`, `user-route.js` és további 14 fájlt, ezért a `modules/executor` buildje és a `modules/webapp` backend indítása ezen a commiton hibára fut. A teljes stack kipróbálásához a `61713a2` előtti állapotra (`7506625`) érdemes visszaállítani ezeket a fájlokat (vagy `git checkout 7506625`), míg a gyökér szimulátor önállóan közvetlenül is buildelhető.

### Klónozás és ág lekérése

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

### Gyökér szimulátor buildelése, tesztelése és futtatása

*(Ezen az ágon a szimulátor `pom.xml` közvetlenül a repó gyökerében található, nem a `simulator/` almappában.)*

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

### Teljes WebApp + Executor + MongoDB stack telepítése és indítása (Docker Compose)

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

*(Sikeres indulás után a szolgáltatások portjai: Frontend `http://localhost:4200`, Backend API `http://localhost:3000`, Spring Executor `http://localhost:8080`, MongoDB `localhost:27017`.)*

### Leállítás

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

*(Az önállóan futtatott konzolos szimulációk automatikusan leállnak a futás végén, vagy `Ctrl+C`-vel szakíthatók meg.)*

---

## Érintett és új fájlok ezen az ágon

### Módosított, átmozgatott és törölt meglévő fájlok

- **Repó-szintű átrendezés (`simulator/*` → gyökér; többi modul → `modules/*`):**
  - `simulator/pom.xml` → `pom.xml` *(módosítva: Lombok 1.18.42, SnakeYAML 2.2, Jackson 2.18.3, `sqlite-jdbc` eltávolítva, Checkstyle fázis módosítva)*
  - `simulator/src/**` → `src/**` *(162+ átmozgatott fájl, 2025-06-29-i `master` állapotból frissítve)*
  - `README.md` *(összevonva a korábbi `simulator/README.md`-vel)*
  - `converter/README.md` → `modules/converter/README.md`
  - `executor/**` → `modules/executor/**`
  - `predictor-ui/**` → `modules/predictor-ui/**`
  - `webapp/README.md` *(törölve, helyette teljes `modules/webapp/`)*
- **Kiemelt módosított forrásfájlok:**
  - `src/main/java/hu/u_szeged/inf/fog/simulator/util/result/SimulatorJobResult.java` *(új `getRuntime()` getter)*
  - `src/main/java/hu/u_szeged/inf/fog/simulator/util/tosca/ToscaParserFull.java` *(SnakeYAML 2.2 `LoaderOptions`)*
  - `src/test/java/hu/u_szeged/inf/fog/simulator/test/prediction/FeatureManagerTest.java` *(`SqLiteManager` inicializálás)*
  - `modules/executor/pom.xml` *(`spring-boot-maven-plugin`, Lombok `1.18.42`)*
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/dao/SimulatorJobDao.java` *(felhasználói kvóta-reset és futásidő/darabszám növelés)*
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/service/SimulatorJobExecutorService.java` *(`saveSimulatorJobResult` hívás frissítve)*
  - `modules/executor/src/main/resources/application.properties` *(Docker MongoDB URI)*
- **A `61713a2` commitban tévesen törölt fájlok (17 db, pl.):**
  - `Modules/executor/dao/model/SimulatorJobDataObject.java` (korábban `executor/src/main/java/.../SimulatorJobDataObject.java`)
  - `Modules/executor/README.md`
  - `Modules/webapp/backend/routes/auth-route.js`
  - `Modules/webapp/backend/routes/user-route.js`
  - `Modules/predictor-ui/scripts/error_metrics.py`
  - `Modules/predictor-ui/ui/src/app/pages/scenario/scenario.component.html`
  - `Modules/webapp/frontend/src/app/modules/configuration/applications-dialog/applications-dialog.component.{html,css}` *(és további 9 spec/config/asset fájl)*

### Újonnan létrehozott fájlok

- **Gyökér konfiguráció:**
  - `.gitignore`
  - `.vscode/settings.json`
- **Docker és telepítés (`modules/`):**
  - `modules/docker-compose.yml`
  - `modules/install.sh`
  - `modules/install.bat`
  - `modules/executor/Dockerfile`
  - `modules/executor/start.sh`
- **Executor felhasználói modell:**
  - `modules/executor/src/main/java/hu/u_szeged/inf/fog/simulator/executor/dao/model/User.java`
- **Teljes WebApp modul (`modules/webapp/`, ~250+ fájl):**
  - `modules/webapp/Dockerfile`, `modules/webapp/README.md`, `modules/webapp/package-lock.json`
  - `modules/webapp/backend/` (`server.js`, `package.json`, `start.sh`, `config/`, `middleware/`, `routes/configuration-route.js`, `routes/properties-route.js`, `services/`)
  - `modules/webapp/frontend/` (`Dockerfile`, `package.json`, `angular.json`, `cypress/`, `e2e/`, `src/app/...`)
  - **Új admin felület komponens:**
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.ts`
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.html`
    - `modules/webapp/frontend/src/app/core/user-management/user-management.component.css`
  - `modules/webapp/util/` *(MongoDB inicializáló szkriptek és `README.md`)*

---

## Összefüggések és átfedések más ágakkal

- **`master` (`master_REPO_MAP_hu.md`):**
  - Erős strukturális átfedés és eltérés: a `webadmin-refactor` gyökeresen átrendezte a mappaszerkezetet (`simulator/` → gyökér, többi modul → `modules/`), és `git merge` helyett kézi másolással (`1601a4e`) frissítette a `simulator` és `predictor-ui` kódot 2025 júniusában.
  - Pozitív átfedés: tartalmazza a `master`-en máig nyitott `FeatureManagerTest` NPE javítását és a `snakeyaml`/`jackson`/`lombok` frissítéseket.
- **`aco-for-applications` (`aco-for-applications_REPO_MAP_hu.md`):**
  - Nincs funkcionális átfedés (ágens/ACO/CBBA vs. webapp/executor/Docker), viszont a `simulator/` → gyökér `src/` átmozgatás miatt közvetett strukturális ütközésben áll minden olyan ággal, amely `simulator/src/` alatt fejleszt.
- **`FL-Module` (`FL-Module_REPO_MAP_hu.md`):**
  - Nincs funkcionális átfedés (`FL-Module` már beolvasztott történeti ág).
- **Megjegyzés:** A repóban létezik egy `origin/refactor` ág is (még nem térképezett), amely strukturális változtatásokat tekintve átfedhet ezzel az ággal.

---

## Redundáns adatok és kódduplikációk

- **Kézi szinkronizálás Git merge helyett (`1601a4e`):** A `simulator` és `predictor-ui` fájlok másolással kerültek át a `master`-ről az új könyvtárakba, ami szétszakította a fájlok Git-előzményeit és duplikált állapotot hozott létre.
- **Felesleges és önmagára hivatkozó `npm` fájlok (`modules/webapp/`):**
  - A `modules/webapp/package-lock.json` árván áll a mappában (nincs mellette `modules/webapp/package.json`), miközben külön `package-lock.json` van a `backend/`, `frontend/` és `util/` mappákban is.
  - A `modules/webapp/backend/package.json` (`"dissect-cf-fog-server": "file:"`) és a `modules/webapp/frontend/package.json` (`"dissect-cf-fog-web-app": "file:"`) önmagát tartalmazza függőségként.
- **`Modules/` vs. `modules/` nagybetűs duplikáció:** A kis-/nagybetűs mappanevek keveredése vezetett a `61713a2` hibás törléshez.
- **Repóba commitolt IDE beállítás:** `.vscode/settings.json` a gyökérben.
- A szimulátor Java magkódjában nincsenek `*V2` / `*Custom` másolt osztályok.

---

## Várható merge-ütközések (konfliktusok)

A `git merge-tree --write-tree master origin/webadmin-refactor` ellenőrzés alapján a közvetlen merge **83 darab Git ütközést** generál:

- **35 db `file location` ütközés** (a `simulator/` → `src/` és `executor/`/`predictor-ui/` → `modules/` átmozgatás miatt).
- **26 db `modify/delete` ütközés** (olyan `master`-en módosított fájlok, amelyek a `simulator/` alól törlődtek ezen az ágon, pl. `WorkflowSimulation.java`, `Prediction.java`, `PredictorLauncher.java`, `WorkflowExecutor.java`, `CentralisedAntOptimiser.java`, `IotWorkflowScheduler.java`, `MaxMinScheduler.java`, `prediction/settings/*.java`).
- **10 db `content` ütközés** (`.gitignore`, `pom.xml`, `README.md`, `predictor-ui/scripts/application.py`, `predictor-ui/ui/main.js`, `preload.js`, `scenario.component.ts`, `electron.service.ts` stb.).
- **7 db `add/add` ütközés** és **5 db `rename/rename` ütközés** (pl. `VmTaskExample.java` és további `demo/simple/` fájlok).

---

## Integrációs / Merge terv

1. **Ne történjen közvetlen `git merge`:** A 83 strukturális konfliktus, a `master` 2025 június utáni fejlesztéseinek megőrzése és a `61713a2` törlések miatt az ágat **szelektív átültetéssel (cherry-pick / modulonkénti portolás)** szabad integrálni a `master` meglévő könyvtárszerkezetébe (`simulator/`, `executor/`, `webapp/`, `predictor-ui/`).
2. **A `61713a2` commitban törölt 17 fájl visszaállítása:** Az átemelés előtt a `7506625` (`61713a2^`) commitból vissza kell nyerni a `SimulatorJobDataObject.java`, `auth-route.js`, `user-route.js`, `error_metrics.py` és a törölt Angular fájlokat.
3. **Szimulátor magjavítások átemelése (`simulator/`):**
   - Átemelni a `SimulatorJobResult.getRuntime()` metódust, a `FeatureManagerTest` `SqLiteManager` inicializálását és a `ToscaParserFull` `LoaderOptions` javítást.
   - Átemelni a `pom.xml` frissítéseket (`lombok:1.18.42` + `annotationProcessorPaths`, `snakeyaml:2.2`, `jackson:2.18.3`), **megtartva** a `master`-en lévő `sqlite-jdbc:3.49.1.0` és `commons-math3:3.6.1` függőségeket.
4. **Executor bővítések átemelése (`executor/`):**
   - Átemelni a `User.java`, `SimulatorJobDao.java` (kvóta-reset és futásidő-növelés), `SimulatorJobExecutorService.java` változásokat, valamint az `executor/pom.xml` `spring-boot-maven-plugin` és `lombok` konfigurációját.
   - Az `application.properties`-ben a `localhost` alapértelmezést érdemes megtartani, és a Docker Compose fájlban `SPRING_DATA_MONGODB_URI` környezeti változóval felülírni.
5. **WebApp és Docker stack tiszta integrálása (`webapp/` + gyökér/Docker):**
   - A `modules/webapp/` tartalmát (a visszaállított route-okkal és frontend fájlokkal) a `webapp/` mappába érdemes elhelyezni, eltávolítva a felesleges `webapp/package-lock.json`-t és az önmagára hivatkozó `file:` függőségeket.
   - A `docker-compose.yml`, a Dockerfájlok és az `install.sh`/`install.bat` szkriptek útvonalait a `master` mappaszerkezetéhez kell igazítani, javítva a `executor/start.sh` hibás `cp /usr/src/app/target/...` parancsát, és lehetőség szerint frissítve a `node:14` alap image-et.
   - Opcionálisan egy gyökérszintű Maven multi-module parent `pom.xml` bevezetésével kiváltható a `simulator/` gyökérbe mozgatása.
6. **Ellenőrzés:** `simulator/` alatt `mvn test` (immár `FeatureManagerTest`-tel együtt), `executor/` alatt `mvn clean package`, majd `docker compose up --build` füstteszt a teljes webes + executor + MongoDB folyamatra.
