<a href="https://github.com/ASimonyan1/seatline"><img src="assets/backend.svg" width="100%" alt="Артём Симонян • Backend Developer • Python и Java"></a>

<p align="center">
  <b>Открыт к работе и стажировкам</b> &nbsp; · &nbsp; Москва &nbsp; · &nbsp; РТУ МИРЭА, бакалавриат
  <br>
  <a href="https://t.me/arti_kx">Telegram @arti_kx</a> &nbsp; · &nbsp; <a href="mailto:artemsimonan81@gmail.com">artemsimonan81@gmail.com</a>
</p>

Меня интересует, что происходит с данными, когда два человека одновременно меняют одну запись или клиент теряет ответ сервера. В учебных проектах воспроизвожу такие ситуации и проверяю поведение API интеграционными тестами.

## [Seatline](https://github.com/ASimonyan1/seatline) · Бронирование билетов

**Python · FastAPI · SQLAlchemy Async · PostgreSQL · Alembic · pytest · Docker Compose**

В демо можно переключаться между двумя зрителями и попробовать занять одно кресло. Бронь действует 90 секунд. Если часть группы уже занята, остальные места остаются свободными. Отдельный тест отправляет 12 одновременных запросов и проверяет, что выигрывает ровно один.

<a href="https://github.com/ASimonyan1/seatline"><img width="100%" src="https://raw.githubusercontent.com/ASimonyan1/seatline/main/docs/seatline.png" alt="Seatline. Схема зала, переключатель зрителей и активная бронь двух мест"></a>

[Как запустить](https://github.com/ASimonyan1/seatline#попробовать-локально) · [Код транзакций](https://github.com/ASimonyan1/seatline/blob/main/seatline/reservations.py) · [Тесты на конкуренцию](https://github.com/ASimonyan1/seatline/blob/main/tests/test_holds.py) · [CI](https://github.com/ASimonyan1/seatline/actions)

## [StudyFlow](https://github.com/ASimonyan1/studyflow-backend) · Планировщик учёбы

**Java 21 · Spring Boot · Hibernate · PostgreSQL · Flyway · JUnit**

Что делать, если при пакетном обновлении одна задача уже изменена с другого устройства? Сервер проверяет версию каждой задачи и при конфликте откатывает весь пакет, включая журнал изменений. Повторный запрос после сетевого сбоя не создаёт дубликат.

[REST API](https://github.com/ASimonyan1/studyflow-backend) · [Архитектурные решения](https://github.com/ASimonyan1/studyflow-backend/blob/main/docs/DECISIONS.md) · [CI](https://github.com/ASimonyan1/studyflow-backend/actions)

Есть и [Android-версия](https://github.com/ASimonyan1/studyflow-android) на Kotlin, Jetpack Compose и Room. Сейчас она работает локально, без синхронизации с сервером.

## Ещё несколько проектов

| Проект | Что можно проверить | Стек |
| --- | --- | --- |
| [Ledger](https://github.com/ASimonyan1/ledger-cpp) | Переводы между счетами, конкурентные списания и откат при ошибке БД | C++20, PostgreSQL, libpq |
| [LeaseQueue](https://github.com/ASimonyan1/leasequeue-cpp) | Повторная выдача задач и защита от устаревших результатов | C++20, Threads, CMake |
| [RepoScout](https://github.com/ASimonyan1/reposcout-android) | Поиск по GitHub, отмена запросов и локальный кеш | Kotlin, Retrofit, Room |
| [Algorithms Lab](https://github.com/ASimonyan1/algorithms-lab) | Сравнение алгоритмов со STL и полным перебором | C++17, ASan, UBSan |
