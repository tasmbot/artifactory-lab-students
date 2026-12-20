# Лабораторная работа: JFrog Artifactory

Локальный стенд Artifactory, публикация и проверка артефактов, автоматизация сборки и деплоя.

## Результаты для проверки

- [Базовый уровень: задания 01–15](#базовый-уровень)
- [PRO: задания 01–10](#уровень-pro)
- [Запуск стенда](#запуск-стенда)

В колонке «Что открыть для проверки» собраны ответы, выводы команд и скриншоты. Условия заданий вынесены в отдельную колонку. Если для задания нет отдельного вывода в репозитории, это указано в таблице.

### Базовый уровень

| № | Задание | Что открыть для проверки | Условие |
|:--:|---|---|---|
| 01 | Запуск стенда | [Отчёт](task01-run/solution.md) | [Условие](task01-run/README.md) |
| 02 | Проверка готовности | [Отчёт](task02-health/solution.md) | [Условие](task02-health/README.md) |
| 03 | Вход в интерфейс, смена пароля | [Скриншот](task03-login/solution.png) | [Условие](task03-login/README.md) |
| 04 | Создание репозитория в интерфейсе | [Скриншот](task04-repo-ui/solution.png) | [Условие](task04-repo-ui/README.md) |
| 05 | Список репозиториев через API | [Отчёт](task05-repo-api/solution.md) | [Условие](task05-repo-api/README.md) |
| 06 | Приложение и архив | [Отчёт](task06-build-app/solution.md) | [Условие](task06-build-app/README.md) |
| 07 | Публикация артефакта | [Отчёт](task07-upload/solution.md) | [Условие](task07-upload/README.md) |
| 08 | Артефакт в интерфейсе | [Скриншот](task08-ui-artifact/solution.png) | [Условие](task08-ui-artifact/README.md) |
| 09 | Скачивание | [Отчёт](task09-download/solution.md) | [Условие](task09-download/README.md) |
| 10 | Проверка целостности (sha256) | [Отчёт](task10-verify/solution.md) | [Условие](task10-verify/README.md) |
| 11 | Выпуск версии 1.0.1 | [Скриншот](task11-new-version/solution.png) | [Условие](task11-new-version/README.md) |
| 12 | Паспорт артефакта через API | [Отчёт](task12-file-info/solution.md) | [Условие](task12-file-info/README.md) |
| 13 | Конвейер: достаём sha256 | [Отчёт](task13-pipe/solution.md) | [Условие](task13-pipe/README.md) |
| 14 | Загрузка с проверкой суммы | [Отчёт](task14-checksum/solution.md) | [Условие](task14-checksum/README.md) |
| 15 | Поиск по хранилищу (AQL) | [Отчёт](task15-aql/solution.md) | [Условие](task15-aql/README.md) |

### Уровень PRO

| № | Задание | Что открыть для проверки | Условие |
|:--:|---|---|---|
| 01 | Retention: чистка старых версий | [Отчёт](pro01-cleanup/solution.md) | [Условие](pro01-cleanup/README.md) |
| 02 | Полноценный скрипт публикации | [Отчёт](pro02-publish/solution.md) | [Условие](pro02-publish/README.md) |
| 03 | Скрипт деплоя последней версии | [Отчёт](pro03-deploy/solution.md) | [Условие](pro03-deploy/README.md) |
| 04 | Права доступа | [Отчёт](pro04-permissions/solution.md) | [Условие](pro04-permissions/README.md) |
| 05 | Пароли вне кода (env, .netrc) | [Отчёт](pro05-secrets/solution.md) | [Условие](pro05-secrets/README.md) |
| 06 | Remote-репозиторий и кэш | [Отчёт](pro06-remote/solution.md) | [Условие](pro06-remote/README.md) |
| 07 | Virtual-репозиторий | [Отчёт](pro07-virtual/solution.md) | [Условие](pro07-virtual/README.md) |
| 08 | Promotion: из dev в прод | [Отчёт](pro08-promotion/solution.md) | [Условие](pro08-promotion/README.md) |
| 09 | Мини-CI/CD: publish + deploy | [Отчёт](pro09-pipeline/solution.md) | [Условие](pro09-pipeline/README.md) |
| 10 | GitHub Actions | [Отчёт](pro10-ci/solution.md) · [Workflow](pro10-ci/publish.yml) | [Условие](pro10-ci/README.md) |

## Запуск стенда

```bash
git clone https://github.com/tasmbot/artifactory-lab-students.git
cd artifactory-lab-students
```

[Инструкция по запуску](task01-run/README.md) · [Проверка готовности](task02-health/README.md) · [Docker Compose](docker-compose.yml)

## Оценка

дз1 

1 задача - 1 балла

2 задачи - 2 балла

3 - 3

4 - 4

5 - 5

6 - 6

7 - 6

8 - 7

9 - 7

10 - 8

11 - 8

12 - 9

13 - 9

14 - 10

15 - 10

дз2


1 задача - 2 балла

2 задачи - 4 балла

3 - 5

4 - 6

5 - 7

6 - 8

7 - 8

8 - 9

9 - 9

10 - 10


## Если что-то не работает

- Стенд долго стартует — нормально до 3–7 минут: `docker compose logs -f`.
- UI не открывается, хотя API жив — проверьте, что в `docker-compose.yml`
  есть строка `JF_JFCONNECT_ENABLED: "false"` (сервис JFConnect в некоторых
  окружениях ломает загрузку интерфейса).
- `401 Unauthorized` — не тот пароль (нужен заданный при первом входе).
- `400 ... Artifactory Pro` — функция только в платной версии, нормально.
- Начать заново: `docker compose down -v && docker compose up -d`.
