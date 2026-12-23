# Реліз і CI

## Що відбувається при тегу `vX.Y.Z`

Push тегу `v*` запускає два workflow:

1. **Portable builds** (`.github/workflows/portable.yml`):
   - `linux x64 bundle` — `holos-tts-core-<версія>-linux-x64.tar.gz`;
   - `linux desktop AppImage (Tauri)` — `holos-tts-core-<версія>-x86_64.AppImage`;
   - `windows x64 bundle` — `holos-tts-core-<версія>-windows-x64.zip`;
   - `windows desktop installer (Tauri NSIS)` — `holos-tts-core-<версія>-windows-x64-setup.exe`;
   - `GitHub Release` — збирає артефакти, генерує `SHA256SUMS` і публікує
     release (`generate_release_notes: true`).
2. **Docker** (`.github/workflows/docker.yml`):
   - нативна збірка `linux/amd64` і `linux/arm64` (без QEMU) push-by-digest;
   - `smoke (linux/arm64)` — healthz, синтез, enroll/delete клону;
   - `publish manifest` — лише після успішного smoke створює в Docker Hub теги
     `0.8.12` (версія) і `latest`; `sha-*` тегів немає;
   - синхронізує overview Docker Hub із `dockerhub/overview.md`.

Pull request у репозиторії: `CI` (збірка + тести + Tauri check) і `Docker`
(`build (PR, amd64)` без публікації). `cache-warm.yml` реагує на push у `main`
для шляхів workflow/скриптів, щотижневий розклад і `workflow_dispatch`.

## Прогрів release-кешів на `main`

GitHub Actions кеші прив'язані до ref. Workflow на тезі може **відновити**
кеші з `main`, але не бачить кеші інших тегів. Тому `.github/workflows/cache-warm.yml`
заздалегідь створює й оновлює кеші під `refs/heads/main`:

| Кеш | Шлях | Що всередині |
|---|---|---|
| `vcpkg-Windows-x64-windows-static-md` | `C:\vcpkg\installed` | drogon + sentencepiece (найдовший крок Windows-збірок, ~35–40 хв без кешу) |
| `ort-1.31.0-linux-x64` | `~/ort` | ONNX Runtime |
| `ort-1.31.0-win-x64-flat` | `C:\ort` | ONNX Runtime |
| `holos-models-v3-bundle-Linux` / `-Windows` | `.model-cache` | моделі портативних збірок |
| `holos-models-v4-cc0-17` | `models` | моделі для arm64 Docker smoke |

- Запуск: push у `main` (зміни workflow/скриптів завантаження моделей),
  щотижня в понеділок `03:17 UTC` (оновлює час останнього доступу, щоб кеші не
  видалялися після 7 днів) і вручну `workflow_dispatch`.
- Використовує `actions/cache/restore@v4` + `actions/cache/save@v4` з тими самими
  ключами/шляхами, що `portable.yml`, `ci.yml` і `docker.yml`.
- Linux-job копіює завантажені моделі з `.model-cache` у `models`, щоб не
  тягнути їх з HF двічі.
- У `portable.yml` явний `Save vcpkg cache` пропускається, якщо
  `vcpkg-cache.outputs.cache-hit == 'true'` — при відновленні з `main` під тегом
  не створюється дублікат ~400 МБ.
- Ліміт кешів репозиторію — ~10 ГіБ; старі кеші тегів/PR варто прибирати, щоб
  звільнити місце (див. GitHub Actions cache API/UI).

## Перевірка релізу

Типовий чекліст після публікації:

1. Release містить 5 файлів + `SHA256SUMS`; суми збігаються.
2. Docker Hub: `morkon06/holostts-core:<версія>` і `latest` — multi-arch
   (`amd64` + `arm64`), без `sha-*`.
3. `/healthz` на розгорнутому контейнері: `version`, `voices: 17`,
   `verbalizer: neural+rule`, `streaming: true`, `cloning: true`.
4. Smoke: синтез (стрім і non-stream), клонування, діалог, експорт WAV.
5. Оновлені примітки релізу (`docs/RELEASE-<версія>.md`) і за потреби коментар
   до відповідного Issue.

Приклад останнього релізу: [v0.8.12](https://github.com/Karnemorkon/holos-tts-core/releases/tag/v0.8.12)
(виправлення Tauri-регресії v0.8.11 — `isTauri` → `inTauri` і регресійний тест
`tests/ui_script_tauri_check.js`).

## Корисні команди

```bash
# статус останніх запусків
gh run list --limit 10
# перевірити артефакти релізу й суми
gh release download v0.8.12 -D dist
(cd dist && sha256sum -c SHA256SUMS)
# кеші репозиторію (потрібен token із actions:read)
gh api repos/Karnemorkon/holos-tts-core/actions/caches --paginate
```
