# Part 1: Публикация Maven-артефакта в GitHub Packages

## Цель задания
Распаковать исходный Maven-проект из архива `artifact.zip`, настроить конфигурацию репозитория и аутентификации (`pom.xml` и `settings.xml`) и опубликовать собранный пакет (`org.artifactory:firstpack:1.6`) в реестр **GitHub Packages** для дальнейшего использования в качестве зависимости.

---

## Пошаговое выполнение

### Шаг 1. Подготовка проекта и создание репозитория на GitHub
1. Распакуйте архив `artifact.zip` в рабочую директорию.
2. На GitHub создайте новый репозиторий (например, `mas-ua/artifactory`).
3. Загрузите распакованные файлы проекта в корень репозитория так, чтобы файл `pom.xml` находился на верхнем уровне.

### Шаг 2. Настройка `pom.xml` для публикации
В корневой `pom.xml` добавьте секцию `<distributionManagement>`, указывающую адрес реестра GitHub Packages для вашего репозитория:

```xml
<distributionManagement>
    <repository>
        <id>github</id>
        <name>GitHub Packages</name>
        <url>https://maven.pkg.github.com/mas-ua/artifactory</url>
    </repository>
</distributionManagement>
```

> **Важно:** Адрес должен начинаться с поддомена `maven.pkg.github.com`, а `<id>github</id>` должен совпадать с идентификатором сервера в `settings.xml`.

### Шаг 3. Настройка `settings.xml` и автоматизация деплоя через GitHub Actions
Чтобы не устанавливать Maven локально и не хранить секретный Personal Access Token в открытом репозитории, создан workflow-файл `.github/workflows/deploy.yml`. При запуске он динамически генерирует `settings.xml` со встроенным `GITHUB_TOKEN` (с правом `packages: write`) и выполняет публикацию:

```yaml
name: Deploy to GitHub Packages

on:
  push:
    branches: [ "main" ]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Create settings.xml
        run: |
          cat <<EOF > settings.xml
          <settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
                    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                                        https://maven.apache.org/xsd/settings-1.0.0.xsd">
            <servers>
              <server>
                <id>github</id>
                <username>${{ github.actor }}</username>
                <password>${{ secrets.GITHUB_TOKEN }}</password>
              </server>
            </servers>
          </settings>
          EOF

      - name: Deploy with Maven
        run: mvn deploy -s settings.xml
```

### Шаг 4. Исправление ошибок и проверка результата
1. Устранена ошибка `HTTP 422 Unprocessable Entity`, возникшая при первоначальной попытке загрузки на `https://github.com` без префикса `maven.pkg.` и пути к репозиторию.
2. После исправления URL на `https://maven.pkg.github.com/mas-ua/artifactory` сборка во вкладке **Actions** завершилась успешно.
3. Опубликованный пакет `org.artifactory:firstpack:1.6` появился в разделе **Packages** репозитория `mas-ua/artifactory`.
