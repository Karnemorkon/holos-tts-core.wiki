# Збірка й тестування

Джерело: [docs/BUILDING.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/BUILDING.md).

## Залежності

- **ONNX Runtime 1.31** (prebuilt tarball; для бандла `holos-onnx` потрібен
  ONNX Runtime ≥ 1.19 через IR version 10; legacy-граф працює і з 1.17).
- **sentencepiece**, **Drogon**, **marisa-trie**, **utf8proc**, **PCRE2**,
  **nlohmann_json**, **dr_wav** (FetchContent), **zlib**, **OpenSSL**.
- CMake, Ninja, компілятор із C++20.

## CMake

```bash
cmake -S . -B build -G Ninja \
    -DCMAKE_BUILD_TYPE=Release \
    -DHOLOS_WITH_ORT=ON \
    -DHOLOS_WITH_SERVER=ON \
    -DHOLOS_WITH_VERBALIZER=ON \
    -DHOLOS_ORT_ROOT=/opt/ort-1.31.0
cmake --build build --parallel
```

Опції для тестів: `-DHOLOS_BUILD_TESTS=ON`; якщо залежності треба підтягнути
через CMake — `-DHOLOS_FETCH_DEPS=ON` (так робить CI).

## Тести

Повний `ctest` — **81 тест**. Єдина відома невдача — upstream Drogon
`CookieSameSite` (не пов'язана з проєктом).

```bash
ctest --test-dir build --output-on-failure
./build/holos-cli version
node tests/ui_script_tauri_check.js   # Tauri-сумісність inline UI-скрипту
```

Golden-тести пропускаються, якщо шлях не задано:

```bash
# neural verbalizer (30/30, gemma 46/46 vs Python ONNX)
cmake -S . -B build \
    -DHOLOS_TEST_VERBALIZER_DIR=/path/to/verbalizer/onnx-int8 \
    -DHOLOS_TEST_VERBALIZER_GEMMA_DIR=/path/to/verbalizer/gemma-int8
ctest --test-dir build -R "verbalizer_neural|gemma_prep|verbalizer_gemma"

# voice encoder (cos ≥0.995 vs Python ORT)
cmake -S . -B build -DHOLOS_TEST_VOICE_ENCODER=/path/to/voice_encoder.onnx
ctest --test-dir build -R "voice_encoder|audio_io|custom_voices"
```

## Нативний запуск

```bash
export HOLOS_MODELS_DIR=$PWD/models
export HOLOS_VERBALIZER_DIR=$PWD/models/verbalizer/gemma-int8  # або "" для rule-only
./build/server/holos-server   # http://localhost:8004
```

Моделі завантажуються скриптом `scripts/download_models.py` — див.
[[Models-and-Voices]].

## Docker

```bash
docker build -f docker/Dockerfile -t holos-tts-core:local .
docker compose build holos-core
```

Образ не містить моделей; у compose їх монтує volume і довантажує `downloader`.

## Tauri-десктоп

Лаунчер лежить у `desktop/tauri`; для `cargo check` потрібні `libwebkit2gtk-4.1-dev`,
`libgtk-3-dev`, `librsvg2-dev`, `libssl-dev`, `pkg-config` і dummy-sidecar
`desktop/tauri/src-tauri/binaries/holos-server-x86_64-unknown-linux-gnu`.
Саме так робить job `tauri cargo check` у CI.

## CI

- **`ci.yml`** (push/PR на `main`): збірка `ORT=ON, SERVER=OFF, VERBALIZER=ON`
  з тестами, перевірка сумісності UI-скрипту з Tauri та `holos-cli version`;
  окремий job `tauri cargo check`.
- **`docker.yml`**: PR — лише build amd64; теги `v*` — нативні amd64+arm64,
  arm64 smoke (healthz + синтез + enroll/delete клону) і публікація маніфесту.
- **`portable.yml`**: теги `v*` — Linux tar.gz, AppImage, Windows zip, NSIS
  setup і GitHub Release з `SHA256SUMS`.
- **`cache-warm.yml`**: прогрів release-кешів на `main` — див. [[Release-and-CI]].

Деталі релізного процесу й кешів — у [[Release-and-CI]].
