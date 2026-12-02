# dsh-go-ru — русская сборка dsh-go

Здесь собирается APK [dsh-go](https://github.com/ccch1mneyyy/dsh-Go) с русским интерфейсом.

- `overlay/` — файлы, которые накладываются на исходники вышестоящего репозитория
  (русские `.arb`, правки `l10n.dart`, нативные `values-ru`).
- `.github/workflows/apk.yml` — сборка: Flutter 3.47.7, Android SDK/NDK, runtime,
  затем `tooling/build-apk.sh`.
- Сборка по умолчанию `--side`: отдельный пакет `...dsh_app.test`, ставится рядом
  с официальным приложением и не трогает его данные.

Готовый APK — во вкладке Actions → последний run → Artifacts.
