Запуск тестов и настройка CI/CD
Локальное выполнение тестов
Для выполнения тестов локально выполните следующие шаги:

Убедитесь, что у вас установлены необходимые инструменты, такие как .NET SDK.
Клонируйте репозиторий проекта:
```bash
git clone https://github.com/Nikita12102006/CICD.git
`````
Перейдите в директорию проекта:
```bash
cd your-project
`````
Выполните команду для запуска тестов:
```bash
dotnet test
`````
После выполнения команды вы увидите результаты тестов в терминале.

Настройка CI/CD
Для автоматизации процесса сборки, тестирования и развертывания можно использовать платформы CI/CD, такие как GitHub Actions, Azure Pipelines или Jenkins. Приведём пример конфигурации для GitHub Actions.

GitHub Actions
Создайте файл .github/workflows/dotnet-desktop.yml в корне вашего проекта.
Добавьте следующее содержимое в файл:
```bash

name: .NET Tests

on:
  push:
    branches:
      - main
      - develop
  pull_request:
    branches:
      - main
      - develop

jobs:
  build-and-test:
    runs-on: windows-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: '8.0' 

    - name: Restore dependencies
      run: dotnet restore

    - name: Build solution
      run: dotnet build --no-restore

    - name: Run tests
      run: dotnet test --no-build --verbosity normal
`````
Этот workflow будет автоматически запускать сборку и тесты при каждом пуше или создании pull request.
