# Конфігурація

Повний перелік і примітки: [docs/CONFIGURATION.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/CONFIGURATION.md).

## Змінні середовища

| Змінна | Типово | Що робить |
|---|---|---|
| `HOLOS_MODELS_DIR` | `/app/models` | база моделей |
| `HOLOS_TRIE` | `$MODELS/stress.trie` | словник наголосів |
| `HOLOS_VOCAB` | `$MODELS/vocab.json` | токенізатор (legacy) |
| `HOLOS_VOICES` | `$MODELS/voices.json` | пресети голосів (legacy; bundle читає `$HOLOS_ONNX/voices.npz`) |
| `HOLOS_ONNX` | `$MODELS/holos_cpu_int8.onnx` | TTS-модель: каталог бандла або legacy `.onnx` |
| `HOLOS_MODEL_FORMAT` | `auto` | `auto` = бандл, якщо є `holos_onnx.json`; `bundle`/`legacy` — примусово |
| `HOLOS_ACCENTOR` | `$MODELS/accentor-lite.onnx` | neural-фолбек наголосу |
| `HOLOS_STRESS_USER` | `$MODELS/stress_user.txt` | словник наголосів користувача |
| `HOLOS_VOICE_ENCODER` | `$MODELS/voice_encoder.onnx` | енкодер для клонування (без нього клонування вимкнено) |
| `HOLOS_SPEAKERS_DIR` | `/app/speakers` | клоновані голоси (`*.npy`) |
| `HOLOS_VERBALIZER_DIR` | `""` (rule-only) | neural-вербалізатор; у Docker-образі типово `verbalizer/gemma-int8` |
| `HOLOS_PORT` | `8004` | HTTP-порт |
| `HOLOS_HOST` | `0.0.0.0` (сервер), `127.0.0.1` (портативні) | інтерфейс; `0.0.0.0` відкриває LAN |
| `HOLOS_THREADS` | авто | потоки ONNX Runtime (`0` = авто, 80% доступних ядер із cgroup-квотою) |
| `HOLOS_METRICS` | `0` | `1` = `[metrics]` логи й `timings` у відповідях |
| `HOLOS_MAX_TEXT_CHARS` | `50000` | ліміт для стрімінгових шляхів (WS, `/v1/audio/speech` зі `stream: true`); `0` = без ліміту |
| `HOLOS_MAX_NONSTREAM_CHARS` | `50000` | ліміт для `/api/synthesize`, `/api/synthesize_dialogue`, `/v1/audio/speech` без стріму; `0` = без ліміту |
| `HOLOS_EXPORT_DIR` | `/tmp/holos-exports` | тимчасові WAV для WS `export: true`; TTL 6 год, очищення на старті |

Ліміти рахуються в **Unicode code points**. Для дуже довгих текстів (сотні тисяч
символів) тримайте `HOLOS_MAX_NONSTREAM_CHARS` нижчим: не-стрімінгові шляхи
тримають кілька копій аудіо в RAM. Для великих обсягів використовуйте WS/стрімінг
або `export: true`.

## Docker

Найпростіший варіант — `docker compose up -d` із репозиторію. Готовий образ із
Docker Hub підключається заміною `build:` на `image: morkon06/holostts-core:0.8.12`;
`downloader` довантажує моделі в `holos_core_models`.

- `8004/tcp` — HTTP API + Web UI.
- `holos_core_models` — моделі, для сервера read-only (`:ro`).
- `holos_core_speakers` — клоновані голоси, writable.
- Примусово перезавантажити моделі:
  `docker compose run --rm downloader python3 scripts/download_models.py --out models --force`
- Типові ліміти compose: `cpus: 12.8` (80% 16-ядерного хоста), `memory: 3g`;
  правте під свій хост.

## Портативні збірки

Ліміти й шляхи задаються змінними середовища, які Tauri-лаунчер передає
sidecar-серверу. Після повного перезапуску застосунку Web UI читає нові значення
з `/healthz`.

**Windows (постійно):**

```powershell
setx HOLOS_MAX_TEXT_CHARS 200000
setx HOLOS_MAX_NONSTREAM_CHARS 200000
setx HOLOS_EXPORT_DIR "$env:LOCALAPPDATA\holos-tts\exports"
```

**AppImage (з термінала):**

```bash
HOLOS_MAX_TEXT_CHARS=200000 \
HOLOS_MAX_NONSTREAM_CHARS=200000 \
HOLOS_EXPORT_DIR="$HOME/.local/share/holos-tts-core/exports" \
./holos-tts-core-0.8.12-x86_64.AppImage
```

Постійні варіанти — `~/.config/environment.d/90-holos.conf` (systemd) або
wrapper-скрипт; приклади в [docs/CONFIGURATION.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/CONFIGURATION.md#портативні-збірки-windows-та-appimage).

## Теги образів і безпека

- `latest` і `0.8.12` — multi-arch (`linux/amd64` + `linux/arm64`), оновлюються
  лише з тегів `v*`; тегів `sha-*` немає.
- Автентифікації немає. Не відкривайте порт у публічну мережу напряму:
  використовуйте reverse proxy з TLS/basic auth або прив’язуйте
  `127.0.0.1:8004:8004`. Для LAN у портативних збірках —
  `HOLOS_HOST=0.0.0.0` (теж без автентифікації).
