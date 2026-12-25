# scrinol-ci-templates

Переиспользуемые GitHub Actions workflows для всех репозиториев Scrinol (`blue-clover-labs`).

**Правило нуля секретов:** этот репозиторий публичный (ограничение GitHub Free для общих `workflow_call`-шаблонов). Здесь нет токенов, паролей, IP-адресов и `.env`. Все секреты читаются только на self-hosted раннере на MacBook Air из macOS Keychain отдельного пользователя `scrinol-ci` и только на `push` в `dev`/`main` (PR из форков запрещены).

## Метки раннеров (MacBook Air, 8 ГБ RAM)

- `[self-hosted, macOS, ARM64, scrinol-light]` — проверки (`fmt`, `clippy`, `gitleaks`, allowlist зависимостей, `cargo-semver-checks`, unit-тесты с `--test-threads=2`, сборка `scrinol-web` и `scrinol-landing`).
- `[self-hosted, macOS, ARM64, scrinol-heavy]` — релизные сборки приложений и мобильных платформ строго по очереди с общим замком `/Users/Shared/air-heavy.lock` (не накладываются на Unity-раннеры).

## Workflows

| Файл | Назначение |
|---|---|
| `.github/workflows/rust-crate.yml` | Проверка, тесты, allowlist зависимостей, `semver-checks` и публикация Rust-крейта в `scrinol-registry` |
| `.github/workflows/desktop-release.yml` | Релиз macOS (`codesign` + `notarytool`), Windows (`cargo-xwin` + `makensis` + опц. `osslsigncode`), опц. Linux (`cargo-zigbuild`) + R2 `manifest.json` (Ed25519) |
| `.github/workflows/mobile-release.yml` | Сборка Android (`cargo-ndk` + Gradle -> R2 / Google Play Console) и iOS (`xcodebuild` -> TestFlight / App Store Connect) |
| `.github/workflows/web-pages.yml` | Сборка и деплой `scrinol-web` / `scrinol-landing` на Cloudflare Pages (preview на `dev`, prod на `main`) |
| `.github/workflows/backend-deploy.yml` | Проверка SQL-миграций expand/contract, статический `x86_64-unknown-linux-musl` бинарник (`cargo-zigbuild`), канареечный деплой с `/readyz` и автооткатом |
