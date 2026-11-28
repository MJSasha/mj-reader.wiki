## Сборка

**Нужно:** JDK 17, Python 3.10+, Android SDK Platform 36, Build Tools 35.0.0.
Gradle 8.13 скачивается проверяемым Wrapper; AGP — 8.13.2.

```sh
git clone git@github.com:MJSasha/mj-reader.git
cd mj-reader
export ANDROID_HOME=/path/to/Android/sdk
./gradlew assembleDebug
```

Либо укажите `sdk.dir` в локальном, неотслеживаемом `local.properties`.
APK: `app/build/outputs/apk/debug/app-debug.apk`.

```sh
# JVM/Python checks + Android build + lint
bash scripts/checks.sh

# После установки app/test APK на выделенный эмулятор
python3 scripts/android-checks.py --device emulator-5554
```

[Подготовка эмулятора, отдельные наборы тестов и скриншоты →](https://github.com/MJSasha/mj-reader/blob/main/docs/TESTING.md)

## CI и выпуск версий

```mermaid
flowchart LR
    Change[Push / Pull request] --> Build[Build + lint + JVM checks]
    Build --> Android[Android: smoke + catalog + visual + Fold]
    Tag[Tag vX.Y.Z] --> Build
    Android --> Gate{Это release tag?}
    Gate -->|Да| Sign[Подпись и проверка APK]
    Sign --> Release[GitHub Release: APK + SHA256SUMS + update.json + notes]
```

- **Checks** работает для `main` и pull request. Логи, JUnit, lint и скриншоты сохраняются в artifacts.
- **Release** запускается по тегу `vX.Y.Z` и повторно проверяет точный commit перед публикацией.
- Версия задаётся в `version.properties`; Android versionCode увеличивается с каждым выпуском.
- Подпись хранится в GitHub Secrets. В публичном Git нет APK, приватных ключей, личных книг и SDK-путей.
- Actions закреплены по commit SHA; Dependabot предлагает обновления.

[Настройка подписи, выпуск и восстановление после ошибок →](https://github.com/MJSasha/mj-reader/blob/main/docs/RELEASING.md)

## Для разработчиков и AI-агентов

| Документ | Назначение |
| --- | --- |
| [AGENTS.md](https://github.com/MJSasha/mj-reader/blob/main/AGENTS.md) | Короткие рабочие инструкции, команды, инварианты и карта файлов |
| [Architecture](https://github.com/MJSasha/mj-reader/blob/main/docs/ARCHITECTURE.md) | Ответственность классов, хранение, жизненный цикл и сетевые потоки |
| [Testing](https://github.com/MJSasha/mj-reader/blob/main/docs/TESTING.md) | Воспроизводимые проверки, ограничения эмулятора, собственные fixtures |
| [Releasing](https://github.com/MJSasha/mj-reader/blob/main/docs/RELEASING.md) | Secrets, теги, подпись, APK и recovery |
| [Design system](https://github.com/MJSasha/mj-reader/blob/main/design-system/mjreader/MASTER.md) | Нативные контролы, темы, доступность и адаптация |
| [Contributing](https://github.com/MJSasha/mj-reader/blob/main/CONTRIBUTING.md) | Подготовка изменений и pull request |
| [Changelog](https://github.com/MJSasha/mj-reader/blob/main/CHANGELOG.md) | История версий |

Код — Java + Android Views, один Gradle-модуль, без сторонних runtime-зависимостей.
Исходники публичны; лицензия на распространение и модификацию пока не выбрана.
