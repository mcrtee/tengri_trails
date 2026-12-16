# Tengri Trails

Сайт для поиска и бронирования путешествий по Кыргызстану. Интерфейс поддерживает кыргызский, русский, английский, испанский, французский и китайский языки.

## Возможности

- Каталог туров с поиском и фильтрами по региону, датам, длительности, цене и сложности.
- Страницы регионов и подробные страницы туров с программой, галереей и датами отправления.
- Форма бронирования и подтверждение заявки.
- Локализация интерфейса на шесть языков.

## Требования

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)

## Запуск в Windows

Откройте PowerShell в папке проекта и выполните:

```powershell
if (-not (Test-Path .\appsettings.json)) {
    Copy-Item .\appsettings.example.json .\appsettings.json
}

dotnet restore
dotnet run
```

Откройте адрес, указанный в выводе команды, например `http://localhost:5000/en`. Путь `/` автоматически перенаправит на подходящий язык.

По умолчанию используется SQLite: база `tengri.db` и необходимые таблицы создаются при запуске. Файл `appsettings.json` содержит локальные настройки и не добавляется в Git; пример безопасной конфигурации находится в [`appsettings.example.json`](appsettings.example.json).

## Интеграции

Для локальной настройки секретов используйте .NET User Secrets, а не добавляйте их в `appsettings.json` или Git:

```powershell
dotnet user-secrets set "Telegram:BotToken" "<токен-бота>"
dotnet user-secrets set "Telegram:ChatId" "<chat-id>"
dotnet user-secrets set "Authentication:Google:ClientId" "<client-id>"
dotnet user-secrets set "Authentication:Google:ClientSecret" "<client-secret>"
```

Telegram и Google OAuth можно настроить по необходимости. Параметры деплоя через Docker и Render описаны в [`DEPLOY.md`](DEPLOY.md).
