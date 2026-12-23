# Діагностика

## Логи

| Середовище | Де дивитися |
|---|---|
| Docker | `docker compose logs -f holos-core`, `docker compose logs downloader` |
| AppImage | `~/.local/share/holos-tts-core/logs/sidecar.log` (або під `XDG_DATA_HOME`) |
| Windows NSIS | `%LOCALAPPDATA%\holos-tts\logs\sidecar.log` |
| Linux tar.gz / Windows zip | вивід консолі / лог поруч із лаунчером |

## Часті проблеми

### Сервіс не стартує / `/healthz` не відповідає

- Перевірте логи контейнера/сервера; `docker compose ps`.
- Переконайтеся, що сервіс `downloader` завершився успішно
  (`condition: service_completed_successfully`), інакше `holos-core` не підніметься.
- Порт `8004` зайнятий — задайте `HOLOS_PORT` або зупиніть старий контейнер.

### Порожній список голосів / немає звуку

- Перевірте `/api/voices` і `/healthz` (`"voices":17`).
- Якщо голосів 29 — лишився старий `voices.npz`. Запустіть downloader без
  `--force` (він завжди освіжає каталог) і перезапустіть сервіс.
- Docker: переконайтеся, що volume `holos_core_models` змонтовано й містить
  `holos-onnx/voices.npz`.
- У Windows/AppImage перевірте, що сторінка взагалі завантажилася (див. нижче).

### Tauri-застосунок: порожній UI на v0.8.11

Це відома регресія v0.8.11 (`const isTauri` конфліктував із non-configurable
`window.isTauri` від Tauri 2). Виправлено у **v0.8.12** (`inTauri`). Оновіться
або перевірте, що використовується новий setup/AppImage.

### Windows: `The requested API version [31] ... 1.17.1` / помилка ONNX Runtime

- Свіжий інсталятор кладе ONNX Runtime 1.31 **поруч** із `holos-server.exe` —
  DLL із `PATH`/старого каталогу не підхоплюються.
- Приберіть старий `onnxruntime.dll`/каталог або створіть чистий Wine-префікс.

### AppImage не запускається

| Симптом | Рішення |
|---|---|
| `error loading libfuse.so.2` | Встановіть FUSE2 (`libfuse2t64`, `fuse2`, `fuse-libs`) або `APPIMAGE_EXTRACT_AND_RUN=1 ./holos-tts-core-*.AppImage` |
| Порожнє вікно / артефакти (Wayland + NVIDIA) | `WEBKIT_DISABLE_DMABUF_RENDERER=1 ./holos-tts-core-*.AppImage` |
| Немає GTK-вікна | Потрібен WebKitGTK 4.1 (`libwebkit2gtk-4.1-0`); у AppImage його немає |
| Тайловий WM (i3/sway/Hyprland) | Додайте floating-правило для вікна HolosTTS |
| LXQt / немає `zenity` | Запускайте з термінала, щоб побачити повідомлення AppRun |

### Моделі не завантажуються

- Перевірте доступ до `huggingface.co` (токен не потрібен).
- Повторіть: Docker —
  `docker compose run --rm downloader python3 scripts/download_models.py --out models`,
  AppImage/Windows — кнопка «Повторити» або повторний запуск.
- Перевірка цілісності без завантаження:
  `python3 scripts/download_models.py --out models --verify-only`.
- Примусово перезавантажити: `--force` (для каталогу голосів `--force` не
  потрібен — `voices.npz` оновлюється завжди).

### Помилки API

| Код | Типові причини |
|---|---|
| `400` | невалідні поля, перевищено ліміт символів, `response_format=mp3`, видалення пресета, невалідний наголос |
| `404` | невідомий голос/клон/експорт/слово; `audio_base64` у `/api/synthesize` |
| `416` | некоректний `Range` для `/api/exports/{id}` |
| `500` | помилка синтезу/моделі — див. логи |
| `503` | вимкнено збереження голосів (немає `voice_encoder.onnx`) або словника (`HOLOS_STRESS_USER`) |

- `text` мінімум 10 code points після trim; ліміти задаються
  `HOLOS_MAX_TEXT_CHARS` / `HOLOS_MAX_NONSTREAM_CHARS` ([[Configuration]]).
- 404 на голос — звірте точну назву з `GET /api/voices` (регістр, пробіли,
  `·` U+00B7). Старі `Speaker_*` не працюють — див. [[Models-and-Voices]].

### Довгі тексти / пам'ять

- Не-стрімінгові шляхи тримають кілька копій аудіо в RAM; для великих текстів
  використовуйте WebSocket/стрімінг або `export: true` (Web UI робить це
  автоматично для довгих текстів і діалогів).
- Стежте за місцем під `HOLOS_EXPORT_DIR` (типово `/tmp/holos-exports`;
  TTL 6 год, очищення старих файлів на старті).
- Не відкривайте порт у публічну мережу без reverse proxy з TLS/авторизацією.

## Де шукати допомогу

- [Issues](https://github.com/Karnemorkon/holos-tts-core/issues) — баги й
  запити; додайте логи, версію (`/healthz`), ОС/Docker/портативний формат.
- [[FAQ]] · [[Configuration]] · [[API]]
