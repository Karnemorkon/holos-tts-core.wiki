# FAQ

## Це офіційний HolosTTS?

Ні. **HolosTTS Core** — незалежна аматорська нативна C++20 обгортка/сервіс. Він
не афілійований, не спонсорований і не підтримується автором оригінальної
нейромережі [patriotyk](https://github.com/patriotyk). Права на оригінальні
моделі й ваги належать їхньому автору; див. disclaimer у
[README](https://github.com/Karnemorkon/holos-tts-core/blob/main/README.md) і
[[Models-and-Voices]].

## Чи потрібен Python у рантаймі?

Ні. Сервер — нативний бінарник C++20 + ONNX Runtime. Python потрібен лише
опційно для завантаження моделей (`scripts/download_models.py`); є також
shell/PowerShell-скрипти без Python.

## Які платформи підтримуються?

- Docker: `linux/amd64` і `linux/arm64`.
- Портативно: Linux x64 (AppImage з GUI і tar.gz) та Windows x64 (NSIS setup і
  zip). Деталі — [[Portable-Builds]].

## Скільки голосів і чи можна додати свій?

17 вбудованих CC0-голосів із каталогу
[Morkon/holos-voices-uk-cc0](https://huggingface.co/datasets/Morkon/holos-voices-uk-cc0)
(назви чутливі до регістру/пробілів/`·`). Можна **клонувати голос із WAV**
(≤60 с, ≤16 МБ, 24 кГц ембеддінг): у Web UI картка «Клонування голосу з WAV» або
`POST /api/voices`. **Не клонуйте чужі голоси без згоди.** Старі `Speaker_*`
вилучені — див. [[Models-and-Voices]].

## Чому `mp3` не працює?

Сервер віддає WAV і PCM16 (`response_format: wav` або `pcm`); `mp3` повертає
`400`. Конвертуйте WAV у потрібний формат клієнтом/ffmpeg.

## Як прискорити довгі тексти або зменшити пам'ять?

- Використовуйте стрімінг (`WS /api/ws/synthesize`, `/v1/audio/speech` із
  `stream: true`, Web UI) або `export: true` для багатосторінкових текстів.
- Для rule-only (без neural-вербалізатора) задайте `HOLOS_VERBALIZER_DIR=""`:
  RSS ~468 МБ замість ~1.1 ГБ.
- `HOLOS_THREADS` можна обмежити на малих VPS; типово авто (80% доступних ядер
  із урахуванням cgroup-квоти).

## Скільки місця займають моделі?

Типовий набір `holos-onnx` — ~0.6–0.8 ГБ (повний HF-репозиторій ~1.8 ГБ; fp32,
legacy та CT2-бекапи не завантажуються без потреби). Каталог голосів —
~21 КБ і оновлюється при кожному запуску downloader'а. Деталі —
[[Models-and-Voices]].

## Чи є автентифікація?

Немає. Не відкривайте порт `8004` у публічну мережу без reverse proxy з
TLS/авторизацією. Для портативних збірок типово слухає лише `127.0.0.1`;
`HOLOS_HOST=0.0.0.0` відкриває LAN (теж без автентифікації).

## Куди зберігаються клони й словник наголосів?

- Клони: `$HOLOS_SPEAKERS_DIR` (Docker volume `holos_core_speakers`), файли
  `<назва>.npy`.
- Словник: `stress_user.txt` (`HOLOS_STRESS_USER`); у Docker / AppImage шляхи —
  у [[Stress-and-Verbalization]] і [[Configuration]].
- В AppImage моделі read-only; дані й логи — у `~/.local/share/holos-tts-core`
  (або під `XDG_DATA_HOME`).

## Яка ліцензія?

Ядро, сервер, UI та оптимізації — **MIT**. Вбудовані 17 голосів — **CC0-1.0**.
Нейромережа HolosTTS (ваги) — MIT, автор [patriotyk](https://github.com/patriotyk).
Вербалізатор Gemma 3 270M — © Google, Gemma Terms of Use; див.
[[Models-and-Voices]].

## Де останні збірки й зміни?

- [Releases](https://github.com/Karnemorkon/holos-tts-core/releases) — актуальна
  версія **v0.8.12** (виправлення Tauri-регресії v0.8.11, UI-збереження WAV,
  стрімінгові клацання).
- [Docker Hub](https://hub.docker.com/r/morkon06/holostts-core) — теги `0.8.12`
  і `latest`, без `sha-*`.
- Історія змін і подробиці — [[Release-and-CI]].
