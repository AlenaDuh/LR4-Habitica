# Лабораторная № 4. API-тестирование Habitica

Коллекция содержит 15 запросов. В неё входят проверки регистрации, входа, доступа к профилю и жизненного цикла привычки. Все учётные данные создаются на локальном стенде. Коллекция рассчитана на последовательный запуск с API-01.

## Запуск на Windows

1. Установи Git, Node.js и Docker Desktop с поддержкой Linux-контейнеров. Запусти Docker Desktop.
2. Выполни в PowerShell из папки распакованного проекта:

```powershell
git init .habitica
git -C .habitica fetch --depth 1 https://github.com/HabitRPG/habitica.git ebba0cabb7b950d9354a76e42ddc4ede25325348
git -C .habitica checkout --detach FETCH_HEAD
Copy-Item .habitica/config.json.example .habitica/config.json
docker compose --project-directory .habitica up -d --build server
docker compose --project-directory .habitica ps
curl.exe --fail --silent --output NUL --write-out "%{http_code}\n" http://localhost:3000/api/v3/content
npm.cmd ci
npm.cmd test
```

Дождись ответа `200` от `/api/v3/content` перед запуском Newman. Если API не готов, посмотри `docker compose --project-directory .habitica logs --tail 100 server mongo`. Успешный прогон Newman возвращает код 0 и создаёт `reports/newman.xml`.

## Ручные прогоны

В Postman Desktop импортируй `habitica-lab4.postman_collection.json`. Выполни **Send** для каждого запроса по порядку, начиная с API-01. API-01 генерирует данные, API-04 сохраняет токен, API-12 сохраняет ID привычки. Результаты проверок видны во вкладке **Test Results**. При повторном полном прогоне начинай с API-01. Ранее сделанные скриншоты публичного Habitica можно приложить отдельно, закрыв ключ и email.

В API-03 проверяются и HTTP-статус, и причина отказа. Если локальный стенд возвращает иной код или формулировку, сравни их с контрактом установленной версии и запиши фактическое поведение. Фразы, попадающие в журнал CI, формируются без вывода токена.

## GitHub Actions

Добавь файлы проекта в свой репозиторий и отправь коммит в `main` или `master`. GitHub Actions поднимет локальный Habitica, запустит Newman и прикрепит `newman-report`. Workflow также запускается в Pull Request и вручную из **Actions → Lab 4 Habitica API → Run workflow**. Он использует ту же версию Habitica, что и команды для Windows. Личный API-токен не нужен.

Заполни фактические результаты и ссылки в `REPORT.md` после настоящих прогонов. Метки «Ожидается» описывают проверку.

[Документация Habitica API](https://apidoc.habitica.com/) · [Локальная установка](https://github.com/HabitRPG/habitica/wiki/Setting-Up-Habitica-for-Local-Development)
