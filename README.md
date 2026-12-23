<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/studio-still.svg" />
  <img src="assets/studio.svg" width="100%" alt="Артём Симонян · Software Developer" />
</picture>

<p align="center">
  <b>Открыт к работе</b>&nbsp; ·&nbsp; Москва<br />
  <a href="https://t.me/arti_kx">@arti_kx</a>&nbsp; ·&nbsp;
  <a href="mailto:artemsimonan81@gmail.com">artemsimonan81@gmail.com</a>
</p>

Делаю веб-приложения на **Vue и React**, пишу API на **Go, Python и Java**. Для Android использую **Kotlin**, для iOS изучаю **Swift и Objective-C**. На **C++** моделирую движение и работаю с многопоточностью.

<p align="center">
  <a href="https://asimonyan1.github.io/pulseboard/"><b>Демо&nbsp;Pulseboard</b></a> &nbsp;
  <a href="https://asimonyan1.github.io/cloudline/"><b>Демо&nbsp;Cloudline</b></a> &nbsp;
  <a href="https://asimonyan1.github.io/iris/"><b>Iris&nbsp;в&nbsp;3D</b></a> &nbsp;
  <a href="https://github.com/ASimonyan1/seatline#попробовать-локально">Запуск&nbsp;Seatline</a> &nbsp;
  <a href="https://github.com/ASimonyan1/studyflow-android#приложение-в-работе">Android&nbsp;UI</a>
</p>

<p align="center">
  <a href="https://github.com/ASimonyan1/cloudline"><img width="378" src="assets/project-cloudline.svg" alt="Cloudline · Прогноз погоды · React · TypeScript · REST API" /></a>
  <a href="https://github.com/ASimonyan1/seatline"><img width="378" src="assets/project-seatline.svg" alt="Seatline · Бронирование билетов · Python · FastAPI · PostgreSQL" /></a>
  <a href="https://github.com/ASimonyan1/studyflow-android"><img width="378" src="assets/project-studyflow-android.svg" alt="StudyFlow · Планировщик задач · Kotlin · Compose · Room" /></a>
  <a href="https://github.com/ASimonyan1/studyflow-backend"><img width="378" src="assets/project-studyflow-backend.svg" alt="StudyFlow API · Версии задач и аудит · Java · Spring Boot · Hibernate" /></a>
  <a href="https://github.com/ASimonyan1/ledger-cpp"><img width="378" src="assets/project-ledger-cpp.svg" alt="Ledger · Переводы между счетами · C++20 · PostgreSQL · libpq" /></a>
  <a href="https://github.com/ASimonyan1/leasequeue-cpp"><img width="378" src="assets/project-leasequeue-cpp.svg" alt="LeaseQueue · Очередь заданий · C++20 · Threads · CMake" /></a>
  <a href="https://github.com/ASimonyan1/iris"><img width="378" src="assets/project-iris.svg" alt="Iris · Кинетический цветок · C++ · Arduino · WebAssembly" /></a>
  <a href="https://github.com/ASimonyan1/reposcout-android"><img width="378" src="assets/project-reposcout-android.svg" alt="RepoScout · Поиск по GitHub · Kotlin · Retrofit · Room" /></a>
</p>

## Как это работает

- **[Dispatch](https://github.com/ASimonyan1/dispatch-django)** · Два мастера видят одну свободную заявку. [Код на Django](https://github.com/ASimonyan1/dispatch-django/blob/main/jobs/services.py) назначает одного исполнителя и записывает событие в той же транзакции. [Тест с двумя потоками](https://github.com/ASimonyan1/dispatch-django/blob/main/jobs/tests/test_edge_cases.py) проверяет и назначение, и журнал.
- **[Stocktrail](https://github.com/ASimonyan1/stocktrail)** · В [демо на Go](https://github.com/ASimonyan1/stocktrail/blob/main/cmd/rush/main.go) 40 покупателей претендуют на 10 кепок. [Тесты с PostgreSQL](https://github.com/ASimonyan1/stocktrail/blob/main/internal/postgres/store_test.go) проверяют, что повторный запрос не спишет товар дважды.
- **[Pulseboard](https://github.com/ASimonyan1/pulseboard)** · В [демо на Vue](https://asimonyan1.github.io/pulseboard/#/rules) можно снизить дневные лимиты у рекламных кампаний с дорогими конверсиями. [Тест Playwright](https://github.com/ASimonyan1/pulseboard/blob/main/e2e/dashboard.spec.js) проверяет, что после перезагрузки страницы изменения можно отменить.
- **[Iris](https://github.com/ASimonyan1/iris)** · В [3D-демо](https://asimonyan1.github.io/iris/) можно включить свою музыку. Подсветка реагирует на громкость сразу, а скорость раскрытия лепестков ограничивает [контроллер на C++](https://github.com/ASimonyan1/iris/blob/main/core/iris.hpp). В браузере он работает через WebAssembly.
- **[Cloudline](https://github.com/ASimonyan1/cloudline)** · Если изменить название города до загрузки результатов, [компонент поиска](https://github.com/ASimonyan1/cloudline/blob/main/src/Search.tsx) отменяет старый запрос. [Графиком прогноза](https://asimonyan1.github.io/cloudline/#demo) можно управлять с клавиатуры.
- **[Seatline](https://github.com/ASimonyan1/seatline)** · Двенадцать клиентов пытаются забронировать одно кресло. [Тест на PostgreSQL](https://github.com/ASimonyan1/seatline/blob/main/tests/test_holds.py#L100-L108) проверяет, что бронь получает только один.
- **[StudyFlow](https://github.com/ASimonyan1/studyflow-android)** · [Android-приложение](https://github.com/ASimonyan1/studyflow-android#приложение-в-работе) хранит задачи локально. Отдельный [Java API](https://github.com/ASimonyan1/studyflow-backend) при конфликте версий [откатывает и сами изменения, и записи в журнале](https://github.com/ASimonyan1/studyflow-backend/blob/main/src/test/java/dev/asimonyan/studyflow/ApiIntegrationTest.java#L74-L82). Синхронизации между проектами пока нет.
- **[Ledger](https://github.com/ASimonyan1/ledger-cpp)** · Если деньги списались, а зачисление не прошло, [интеграционный тест](https://github.com/ASimonyan1/ledger-cpp/blob/main/tests/integration.py#L88-L103) проверяет оба баланса и повтор перевода с тем же ключом.
- **[LeaseQueue](https://github.com/ASimonyan1/leasequeue-cpp)** · Если обработчик опоздал, задачу получает другой. [Старый токен](https://github.com/ASimonyan1/leasequeue-cpp/blob/main/tests/http_tests.py#L103-L124) уже не даёт подтвердить результат.
- **[RepoScout](https://github.com/ASimonyan1/reposcout-android)** · В поиске по GitHub [запоздалый ответ](https://github.com/ASimonyan1/reposcout-android/blob/main/app/src/test/java/dev/asimonyan/reposcout/ScoutViewModelTest.kt#L33-L60) не перезапишет результаты нового запроса. При сбое сети приложение ищет нужную страницу в Room.

## Ещё проекты и инструменты

**[PartShelf](https://github.com/ASimonyan1/partshelf-php)** · Каталог велозапчастей на PHP и PDO. [Корзина](https://github.com/ASimonyan1/partshelf-php/blob/main/src/Cart.php) пересчитывает сумму при изменении цен и остатков. [Тесты на MySQL и SQLite](https://github.com/ASimonyan1/partshelf-php/actions/workflows/tests.yml) проверяют обе базы на одинаковых сценариях.

**[PermitDesk](https://github.com/ASimonyan1/permitdesk-ios)** · Городские заявки на iOS. [Модуль на Objective-C](https://github.com/ASimonyan1/permitdesk-ios/blob/main/App/Import/PDImporter.m) проверяет JSON в фоновой очереди, а SwiftUI показывает список и закладки.<br />
**[Algorithms Lab](https://github.com/ASimonyan1/algorithms-lab)** · Алгоритмы на C++17, [сравнение со STL и полным перебором](https://github.com/ASimonyan1/algorithms-lab/blob/main/tests/test_algolab.cpp#L72-L115).<br />
**[Virtual Shell](https://github.com/ASimonyan1/configuration-management-shell)** · На Python реализована [виртуальная файловая система с проверкой CSV](https://github.com/ASimonyan1/configuration-management-shell/blob/main/src/vfs.py#L77-L123).

| Область | Технологии в проектах |
| --- | --- |
| Веб | JavaScript, TypeScript, Vue 3, Vue Router, Vuex, React, HTML, CSS, SCSS, SVG, Vite |
| API | Go, Gin, Python, FastAPI, Java, Spring Boot |
| Базы данных | SQL, PostgreSQL, Redis, pgx, SQLAlchemy, Alembic, Hibernate, Flyway |
| Android | Kotlin, Jetpack Compose, Coroutines, Flow, Room, Retrofit |
| iOS | Swift, SwiftUI, Objective-C, URLSession, NSOperationQueue, XCTest, XCUITest |
| Системная разработка | C++17/20, STL, потоки, CMake, libpq |
| Моделирование | Arduino Uno, каналы DMX, WebAssembly, Three.js, Web Audio |
| Тесты и сборка | Git, GitHub Actions, Docker Compose, Gradle, pytest, JUnit, Vitest, Playwright |

<sub>РТУ МИРЭА · бакалавриат</sub>
