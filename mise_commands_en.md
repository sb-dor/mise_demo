# mise: a cheat sheet for Flutter projects

Every command from our conversation, in order. Tested with mise 2026.11.16 (macOS, zsh).

**mise in a nutshell.** A version manager for any tool (Flutter, Node, Python and so on): like fvm, but for everything at once. The versions are written to a `mise.toml` file in the project. When you enter the project folder, mise switches to the versions the project needs; your usual (global) Flutter stays untouched. Downloaded versions live in `~/.local/share/mise/installs/` and are shared between all projects.

## Contents

1. [Install mise](#1-install-mise-once-per-computer)
2. [See the versions](#2-see-the-versions)
3. [A project without mise.toml yet](#3-a-project-without-misetoml-yet)
4. [A cloned project that already has mise.toml](#4-a-cloned-project-that-already-has-misetoml)
5. [Check and set up the IDE](#5-check-and-set-up-the-ide)
6. [Common problems](#6-common-problems)
7. [What else to add to a Flutter project](#7-what-else-to-add-to-a-flutter-project)
8. [What these tools are called](#8-what-these-tools-are-called)
9. [A complete mise.toml](#9-a-complete-misetoml)

---

## 1. Install mise (once per computer)

**Install with Homebrew:**

```bash
brew install mise
```

**Check that it installed:**

```bash
mise --version
```

It prints the version, for example `2026.11.16 macos-arm64`.

**Hook mise into the shell.** Adds a line to `~/.zshrc` so that mise switches versions when you enter a project folder:

```bash
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
```

**Apply the change** (or just open a new terminal tab):

```bash
source ~/.zshrc
```

**Check that everything works:**

```bash
mise doctor
```

The output must contain `activated: yes`.

---

## 2. See the versions

**The 20 newest Flutter versions you can download:**

```bash
mise ls-remote flutter | tail -20
```

| Part | What it does |
|---|---|
| `mise ls-remote flutter` | asks the internet for the list of every Flutter version (oldest to newest). It downloads nothing |
| `\|` | the "pipe": passes the output of the left command to the right one |
| `tail -20` | keeps the last 20 lines, that is, the newest versions |

**Only some versions** (`grep` keeps only the lines with the given text, here the 3.35.x versions):

```bash
mise ls-remote flutter | grep '^3\.35'
```

**What you already installed with mise:**

```bash
mise ls
```

> **Note:** mise writes Flutter versions without the `-stable` suffix: just `3.35.7`, not `3.35.7-stable`. That is why `grep stable` finds nothing.

---

## 3. A project without mise.toml yet

**Step 1. Find out which Flutter version the project needs.** Look in this order:

- the `.fvmrc` file, if the project used fvm: the version is written there directly;
- the `README` or the CI files (`.github/workflows/*.yaml`): they often give a `flutter-version`;
- the `sdk: ^3.x` line in `pubspec.yaml`: the minimum Dart version;
- or ask the team.

**Step 2. Go to the project root** (where `pubspec.yaml` is):

```bash
cd /Users/avaz/StudioProjects/mise_demo
```

**Step 3. Pin the version to the project:**

```bash
mise use flutter@3.35.7
```

mise downloads this Flutter (about 1 GB) and creates a `mise.toml` file in the project:

```toml
[tools]
flutter = "3.35.7"
```

**Step 4. Add more tools the same way, if you need them.** They are added to the same `mise.toml`:

```bash
mise use node@22
```

**Step 5. Commit `mise.toml`.** Then everyone on the team gets the same version. If the project had a `.fvmrc`, agree with the team which one stays, so the version is not written in two places.

---

## 4. A cloned project that already has mise.toml

**Allow mise to read the project's file.** mise does not trust other people's configs on its own, because `mise.toml` can contain commands:

```bash
mise trust
```

**Install everything listed in `mise.toml`:**

```bash
mise install
```

**Check:**

```bash
flutter --version
```

Then `flutter pub get` and `flutter run` as usual.

---

## 5. Check and set up the IDE

**The version inside and outside the project.** Inside the project folder you get the version from `mise.toml` (for example, 3.35.7):

```bash
flutter --version
```

Outside the project you keep your usual version (3.50):

```bash
cd .. && flutter --version
```

**The Flutter SDK path for the IDE:**

```bash
mise where flutter
```

- **Android Studio:** Settings → Languages & Frameworks → Flutter → Flutter SDK path, paste this path.
- **VS Code:** set the path in `.vscode/settings.json` under the `"dart.flutterSdkPath"` key.

IDEs do not see mise on their own, so you set the path once by hand.

---

## 6. Common problems

**`flutter pub get` fails after switching to an older Flutter.** The `sdk: ^3.14.0` line in `pubspec.yaml` asks for a newer Dart than the older Flutter has. Flutter 3.35 has Dart 3.9, so set:

```yaml
environment:
  sdk: ^3.9.0
```

If a package complains (for example `flutter_lints`), lower its version in `dev_dependencies`.

**The version does not switch when you enter the folder.** Run `mise doctor`: it must say `activated: yes`. If it says `no`, repeat the shell setup steps from section 1.

**For a quick try without a 1 GB download,** install a small tool. It works the same way:

```bash
mise use jq@latest
```

---

## 7. What else to add to a Flutter project

### Tools (`[tools]`)

| Tool | Why in a Flutter project |
|---|---|
| `java` | the JDK for Android builds (Gradle). Usually 17, for example `temurin-17` |
| `ruby` + `cocoapods` | CocoaPods for iOS/macOS: `pod install` does not work without it |
| `"gem:fastlane"` | fastlane: automated publishing to the App Store and Google Play |
| `firebase` | the Firebase CLI, if the project uses Firebase (`flutterfire configure` needs it too) |
| `node` | if the project has Cloud Functions, a website or JS scripts |
| `lefthook` | git hooks: for example, `dart format` and `flutter analyze` before every commit |
| `gh` | the GitHub CLI: PRs and releases from the terminal |
| `jq`, `yq` | JSON and YAML processing in scripts and CI |
| `android-sdk` | the Android SDK, handy on CI servers |
| `rust` | if there is a native part written in Rust |

A `mise.toml` for a typical project:

```toml
[tools]
flutter = "3.35.7"
java = "temurin-17"
ruby = "3.3"
cocoapods = "1.16"
firebase = "latest"
lefthook = "latest"
```

### Tasks (`[tasks]`)

Commands you are tired of typing by hand. Run them with `mise run <name>`, for example `mise run gen` or `mise run check`.

```toml
[tasks.gen]
description = "Code generation (freezed, json_serializable)"
run = "dart run build_runner build --delete-conflicting-outputs"

[tasks.check]
description = "Formatting, analysis and tests"
run = [
  "dart format --set-exit-if-changed .",
  "flutter analyze",
  "flutter test",
]

[tasks.clean]
run = ["flutter clean", "flutter pub get"]
```

### Environment variables (`[env]`)

Set when you enter the project folder:

```toml
[env]
API_URL = "https://dev.example.com"
```

Do not put secrets (keys, tokens) in `mise.toml`: it is in git. Use `mise.local.toml` for them and add it to `.gitignore`.

### Where to start

`flutter` + `java`; for iOS also `ruby` + `cocoapods`; the rest as needed. Two caveats:

- `ruby` can take a while to install through mise.
- By default Flutter uses the JDK from Android Studio, not the one from mise. To make it use mise's Java, run the command below. This setting is global, not per project:

```bash
flutter config --jdk-dir "$(mise where java)"
```

---

## 8. What these tools are called

**Version managers** (also called tool version managers or runtime version managers).

### For a single tool

| Tool | For |
|---|---|
| fvm, puro | Flutter |
| nvm, fnm, volta | Node.js |
| pyenv | Python |
| rbenv, rvm | Ruby |
| SDKMAN! | Java, Kotlin, Gradle |
| rustup | Rust (more often called a toolchain manager) |

### Polyglot version managers, for every language at once

- **asdf**: the old and best-known one;
- **mise**: a faster replacement, compatible with asdf plugins;
- **proto**: a similar one, from the moonrepo team.

mise also does two things that usually take separate programs:

- a **task runner** (like `make` or `just`): the `[tasks]` section;
- an **environment variable manager** (like **direnv**): the `[env]` section.

---

## 9. A complete mise.toml

This is what the whole file can look like in the root of a Flutter project (next to `pubspec.yaml`). The example is tested: mise reads it without errors. Keep only what your project needs.

```toml
# mise.toml: lives in the root of the Flutter project, committed to git

# Tool versions. `mise install` installs them, and mise switches
# to them when you enter the project folder.
[tools]
flutter = "3.35.7"
java = "temurin-17"          # the JDK for Android builds
ruby = "3.3"                 # needed by CocoaPods and fastlane
cocoapods = "1.16"           # iOS/macOS dependencies
"gem:fastlane" = "latest"    # publishing to the stores
firebase = "latest"          # the Firebase CLI
lefthook = "latest"          # git hooks

# Environment variables. Do NOT put secrets here (the file is in git).
[env]
APP_ENV = "dev"
API_URL = "https://dev.example.com"

# Tasks. Run: mise run <name>. List: mise tasks
[tasks.setup]
description = "Prepare the project after cloning"
run = [
  "flutter pub get",
  "lefthook install",
]

[tasks.gen]
description = "Code generation (freezed, json_serializable)"
run = "dart run build_runner build --delete-conflicting-outputs"

[tasks.check]
description = "Formatting, analysis and tests"
run = [
  "dart format --set-exit-if-changed .",
  "flutter analyze",
  "flutter test",
]

[tasks.clean]
description = "Clean the build and fetch the packages again"
run = ["flutter clean", "flutter pub get"]

[tasks."ios:pods"]
description = "Install CocoaPods for iOS"
dir = "ios"                  # the command runs in the ios/ folder
run = "pod install"

[tasks."build:apk"]
description = "Release APK (checks first)"
depends = ["check"]          # the check task runs first
run = "flutter build apk --release --dart-define=API_URL=$API_URL"
```

### mise.local.toml: secrets, only on your computer

```toml
# mise.local.toml: NOT committed, add it to .gitignore
[env]
API_KEY = "your-key"
```

mise merges both files: in the project folder you get both `API_URL` and `API_KEY`. Add this line to `.gitignore`:

```gitignore
mise.local.toml
```

### How to use it

| Command | What it does |
|---|---|
| `mise install` | installs every tool from `[tools]` |
| `mise tasks` | lists the tasks with their descriptions |
| `mise run setup` | `flutter pub get` and git hook setup |
| `mise run check` | formatting, analysis, tests |
| `mise run build:apk` | `check` first, then the APK build |
| `mise env` | shows the variables mise sets |
