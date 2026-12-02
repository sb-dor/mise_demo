# mise: шпаргалка для Flutter-проектов

Все команды из нашего разговора, по порядку. Проверено на mise 2026.11.16 (macOS, zsh).

**Что такое mise в двух словах.** Менеджер версий для любых инструментов (Flutter, Node, Python и т.д.): то же самое, что fvm, но для всего сразу. Версии записываются в файл `mise.toml` в проекте. Когда вы заходите в папку проекта, mise сам подставляет нужную версию; ваш обычный (глобальный) Flutter не трогается. Скачанные версии лежат в `~/.local/share/mise/installs/` и общие для всех проектов.

## Содержание

1. [Установка mise](#1-установка-mise-один-раз-на-компьютер)
2. [Посмотреть версии](#2-посмотреть-версии)
3. [Новый проект без mise.toml](#3-новый-проект-в-котором-ещё-нет-misetoml)
4. [Склонированный проект с mise.toml](#4-склонированный-проект-в-котором-misetoml-уже-есть)
5. [Проверка и настройка IDE](#5-проверка-и-настройка-ide)
6. [Частые проблемы](#6-частые-проблемы)
7. [Что ещё добавить во Flutter-проект](#7-что-ещё-добавить-во-flutter-проект)
8. [Как называются такие инструменты](#8-как-называются-такие-инструменты)
9. [Полный пример mise.toml](#9-полный-пример-misetoml)

---

## 1. Установка mise (один раз на компьютер)

**Установить через Homebrew:**

```bash
brew install mise
```

**Проверить, что установился:**

```bash
mise --version
```

Должна появиться версия, например `2026.11.16 macos-arm64`.

**Подключить mise к терминалу.** Добавляет строку в `~/.zshrc`, чтобы mise переключал версии при входе в папку проекта:

```bash
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
```

**Применить настройку** (или просто откройте новую вкладку терминала):

```bash
source ~/.zshrc
```

**Проверить, что всё работает:**

```bash
mise doctor
```

В выводе должно быть `activated: yes`.

---

## 2. Посмотреть версии

**Последние 20 версий Flutter, которые можно скачать:**

```bash
mise ls-remote flutter | tail -20
```

| Часть | Что делает |
|---|---|
| `mise ls-remote flutter` | спрашивает в интернете список всех версий Flutter (от старых к новым). Ничего не скачивает |
| `\|` | «труба»: передаёт вывод левой команды правой |
| `tail -20` | оставляет последние 20 строк, то есть самые новые версии |

**Только определённые версии** (`grep` оставляет только строки с нужным текстом, здесь версии 3.35.x):

```bash
mise ls-remote flutter | grep '^3\.35'
```

**Что уже установлено у вас через mise:**

```bash
mise ls
```

> **Важно:** версии Flutter в mise пишутся без приписки `-stable`: просто `3.35.7`, а не `3.35.7-stable`. Поэтому `grep stable` ничего не находит.

---

## 3. Новый проект, в котором ещё нет mise.toml

**Шаг 1. Узнать, какая версия Flutter нужна проекту.** Смотрите по порядку:

- файл `.fvmrc`, если проект был на fvm: там версия записана прямо;
- `README` или CI-файлы (`.github/workflows/*.yaml`): там часто указан `flutter-version`;
- `pubspec.yaml`, строка `sdk: ^3.x`: это минимальная версия Dart;
- или спросите команду.

**Шаг 2. Перейти в корень проекта** (где лежит `pubspec.yaml`):

```bash
cd /Users/avaz/StudioProjects/mise_demo
```

**Шаг 3. Закрепить версию за проектом:**

```bash
mise use flutter@3.35.7
```

mise скачает этот Flutter (около 1 ГБ) и создаст в проекте файл `mise.toml`:

```toml
[tools]
flutter = "3.35.7"
```

**Шаг 4. Если нужны ещё инструменты, добавить их так же.** Они допишутся в тот же `mise.toml`:

```bash
mise use node@22
```

**Шаг 5. Закоммитить `mise.toml`.** Тогда у всех в команде будет одна и та же версия. Если в проекте был `.fvmrc`, договоритесь с командой, что остаётся, чтобы версия не была записана в двух местах.

---

## 4. Склонированный проект, в котором mise.toml уже есть

**Разрешить mise читать файл проекта.** mise не доверяет чужим конфигам автоматически, потому что в `mise.toml` могут быть команды:

```bash
mise trust
```

**Установить всё, что записано в `mise.toml`:**

```bash
mise install
```

**Проверить:**

```bash
flutter --version
```

Дальше `flutter pub get`, `flutter run` как обычно.

---

## 5. Проверка и настройка IDE

**Версия внутри проекта и вне его.** В папке проекта будет версия из `mise.toml` (например, 3.35.7):

```bash
flutter --version
```

Вне проекта останется ваша обычная версия (3.50):

```bash
cd .. && flutter --version
```

**Путь к Flutter SDK для IDE:**

```bash
mise where flutter
```

- **Android Studio:** Settings → Languages & Frameworks → Flutter → Flutter SDK path, вставить этот путь.
- **VS Code:** в `.vscode/settings.json` указать путь в ключе `"dart.flutterSdkPath"`.

IDE сами mise не видят, поэтому путь указывается один раз вручную.

---

## 6. Частые проблемы

**`flutter pub get` падает после перехода на старый Flutter.** В `pubspec.yaml` строка `sdk: ^3.14.0` требует Dart новее, чем есть в старом Flutter. Во Flutter 3.35 Dart 3.9, поэтому нужно поставить:

```yaml
environment:
  sdk: ^3.9.0
```

Если ругается на пакет (например, `flutter_lints`), уменьшите его версию в `dev_dependencies`.

**Версия не переключается при входе в папку.** Проверьте `mise doctor`: нужно `activated: yes`. Если `no`, повторите шаги подключения к терминалу из раздела 1.

**Для быстрой пробы без скачивания 1 ГБ** поставьте маленькую утилиту. Механизм тот же:

```bash
mise use jq@latest
```

---

## 7. Что ещё добавить во Flutter-проект

### Инструменты (`[tools]`)

| Инструмент | Зачем во Flutter-проекте |
|---|---|
| `java` | JDK для сборки Android (Gradle). Обычно 17, например `temurin-17` |
| `ruby` + `cocoapods` | CocoaPods для iOS/macOS: без него не работает `pod install` |
| `"gem:fastlane"` | fastlane: автоматическая публикация в App Store и Google Play |
| `firebase` | Firebase CLI, если проект на Firebase (нужен и для `flutterfire configure`) |
| `node` | если в проекте есть Cloud Functions, сайт или скрипты на JS |
| `lefthook` | git-хуки: например, `dart format` и `flutter analyze` перед каждым коммитом |
| `gh` | GitHub CLI: PR и релизы из терминала |
| `jq`, `yq` | разбор JSON и YAML в скриптах и CI |
| `android-sdk` | Android SDK, удобно для CI-серверов |
| `rust` | если есть нативная часть на Rust |

Пример `mise.toml` для типичного проекта:

```toml
[tools]
flutter = "3.35.7"
java = "temurin-17"
ruby = "3.3"
cocoapods = "1.16"
firebase = "latest"
lefthook = "latest"
```

### Задачи (`[tasks]`)

Команды, которые надоело набирать руками. Запуск: `mise run <имя>`, например `mise run gen` или `mise run check`.

```toml
[tasks.gen]
description = "Кодогенерация (freezed, json_serializable)"
run = "dart run build_runner build --delete-conflicting-outputs"

[tasks.check]
description = "Форматирование, анализ и тесты"
run = [
  "dart format --set-exit-if-changed .",
  "flutter analyze",
  "flutter test",
]

[tasks.clean]
run = ["flutter clean", "flutter pub get"]
```

### Переменные окружения (`[env]`)

Подставляются, когда вы заходите в папку проекта:

```toml
[env]
API_URL = "https://dev.example.com"
```

Секреты (ключи, токены) в `mise.toml` не пишите, он лежит в git. Для них есть `mise.local.toml`, который добавляют в `.gitignore`.

### С чего начать

`flutter` + `java`; для iOS ещё `ruby` + `cocoapods`; остальное по необходимости. Две оговорки:

- `ruby` через mise может ставиться долго.
- Flutter по умолчанию берёт JDK из Android Studio, а не из mise. Чтобы он взял Java из mise, выполните команду ниже. Эта настройка глобальная, а не только для проекта:

```bash
flutter config --jdk-dir "$(mise where java)"
```

---

## 8. Как называются такие инструменты

**Менеджеры версий** (version managers; ещё говорят tool version manager или runtime version manager).

### Для одного инструмента

| Инструмент | Для чего |
|---|---|
| fvm, puro | Flutter |
| nvm, fnm, volta | Node.js |
| pyenv | Python |
| rbenv, rvm | Ruby |
| SDKMAN! | Java, Kotlin, Gradle |
| rustup | Rust (его чаще называют toolchain manager) |

### Универсальные (polyglot version manager), для всех языков сразу

- **asdf**: старый и самый известный;
- **mise**: его более быстрая замена, совместимая с плагинами asdf;
- **proto**: похожий, от команды moonrepo.

mise умеет ещё две вещи, которые обычно делают отдельные программы:

- **task runner** (как `make` или `just`): раздел `[tasks]`;
- **менеджер переменных окружения** (как **direnv**): раздел `[env]`.

---

## 9. Полный пример mise.toml

Так может выглядеть весь файл в корне Flutter-проекта (рядом с `pubspec.yaml`). Этот пример проверен: mise читает его без ошибок. Оставьте только то, что нужно вашему проекту.

```toml
# mise.toml: лежит в корне Flutter-проекта и коммитится в git

# Версии инструментов. mise ставит их командой `mise install`
# и подставляет, когда вы заходите в папку проекта.
[tools]
flutter = "3.35.7"
java = "temurin-17"          # JDK для сборки Android
ruby = "3.3"                 # нужен для CocoaPods и fastlane
cocoapods = "1.16"           # iOS/macOS зависимости
"gem:fastlane" = "latest"    # публикация в сторы
firebase = "latest"          # Firebase CLI
lefthook = "latest"          # git-хуки

# Переменные окружения. Секреты сюда НЕ писать (файл в git).
[env]
APP_ENV = "dev"
API_URL = "https://dev.example.com"

# Задачи. Запуск: mise run <имя>. Список: mise tasks
[tasks.setup]
description = "Подготовить проект после клонирования"
run = [
  "flutter pub get",
  "lefthook install",
]

[tasks.gen]
description = "Кодогенерация (freezed, json_serializable)"
run = "dart run build_runner build --delete-conflicting-outputs"

[tasks.check]
description = "Форматирование, анализ и тесты"
run = [
  "dart format --set-exit-if-changed .",
  "flutter analyze",
  "flutter test",
]

[tasks.clean]
description = "Очистить сборку и заново скачать пакеты"
run = ["flutter clean", "flutter pub get"]

[tasks."ios:pods"]
description = "Установить CocoaPods для iOS"
dir = "ios"                  # команда выполнится в папке ios/
run = "pod install"

[tasks."build:apk"]
description = "Release APK (сначала проверки)"
depends = ["check"]          # сначала выполнится задача check
run = "flutter build apk --release --dart-define=API_URL=$API_URL"
```

### mise.local.toml: секреты, только на вашем компьютере

```toml
# mise.local.toml: НЕ коммитится, добавьте его в .gitignore
[env]
API_KEY = "ваш-ключ"
```

mise объединяет оба файла: в папке проекта будут и `API_URL`, и `API_KEY`. В `.gitignore` добавьте строку:

```gitignore
mise.local.toml
```

### Как этим пользоваться

| Команда | Что делает |
|---|---|
| `mise install` | ставит все инструменты из `[tools]` |
| `mise tasks` | показывает список задач с описаниями |
| `mise run setup` | `flutter pub get` и установка git-хуков |
| `mise run check` | форматирование, анализ, тесты |
| `mise run build:apk` | сначала `check`, потом сборка APK |
| `mise env` | показывает, какие переменные подставит mise |
