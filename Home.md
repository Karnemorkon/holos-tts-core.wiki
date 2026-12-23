# HolosTTS Core Wiki

Нативне **C++20** ядро українського синтезу мовлення (TTS) на базі ONNX Runtime:
один сервіс на порту `8004` з REST API, OpenAI-сумісним `/v1/audio/speech`,
WebSocket-стрімінгом, вбудованим Web UI та клонуванням голосу. Python у рантаймі
не потрібен.

- **Голоси:** 17 CC0-пресетів + власні клони з WAV (24 кГц).
- **Вербалізація:** `neural` (Gemma-3-270M int8), `rule` або `off`.
- **Наголоси:** словник marisa-trie + accentor-lite для OOV; ручний `+` і
  `stress_user.txt`.
- **Формати:** `wav`, `pcm`; стрімінг через WS/PCM16 або chunked HTTP.
- **Постачання:** Docker (`linux/amd64` + `linux/arm64`) і портативні збірки:
  Linux AppImage, Linux tar.gz, Windows NSIS installer, Windows zip.

Актуальний реліз — **[v0.8.12](https://github.com/Karnemorkon/holos-tts-core/releases/tag/v0.8.12)**
(останній завжди в [Releases](https://github.com/Karnemorkon/holos-tts-core/releases/latest)).
Образ: [`morkon06/holostts-core`](https://hub.docker.com/r/morkon06/holostts-core)
(`0.8.12` і `latest`).

## Навігація

| Розділ | Про що |
|---|---|
| [[Quick-Start]] | Docker, перший синтез, Web UI, портативні збірки |
| [[API]] | REST, OpenAI, WebSocket, клонування, словник наголосів |
| [[Configuration]] | Змінні середовища, Docker volumes, ліміти, безпека |
| [[Portable-Builds]] | AppImage, tar.gz, Windows setup/zip, діагностика |
| [[Models-and-Voices]] | Моделі, 17 голосів, завантаження, клонування |
| [[Stress-and-Verbalization]] | Автонаголос, `+`, `stress_user.txt`, вербалізація |
| [[Building-and-Testing]] | Збірка з джерела, тести, Tauri, CI |
| [[Release-and-CI]] | Релізний процес, кеші, артефакти, перевірки |
| [[Troubleshooting]] | Типові проблеми й логи |
| [[FAQ]] | Короткі відповіді та обмеження |

Глибша технічна документація лежить у репозиторії:
[README](https://github.com/Karnemorkon/holos-tts-core/blob/main/README.md) ·
[docs/API.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/API.md) ·
[docs/CONFIGURATION.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/CONFIGURATION.md) ·
[docs/PORTABLE.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/PORTABLE.md) ·
[docs/BUILDING.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/BUILDING.md) ·
[docs/ARCHITECTURE.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/ARCHITECTURE.md) ·
[docs/MODELS.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/MODELS.md) ·
[docs/MIGRATION.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/MIGRATION.md).

## Швидкий приклад

```bash
# Docker з репозиторію (моделі ~0.8 ГБ довантажуються при першому старті)
docker compose up -d
curl http://localhost:8004/healthz

# Web UI: http://localhost:8004/
# Перший синтез:
curl -s -X POST http://localhost:8004/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"input":"Привіт, світе! Це тест синтезу мовлення українською.","voice":"Жіноче контральто · доросле · темне"}' \
  -o out.wav
```

## Важливо

- Автентифікації немає: не відкривайте `8004` у публічну мережу без reverse proxy
  з TLS/авторизацією або прив’язуйте порт до `127.0.0.1`.
- Проєкт є незалежною аматорською обгорткою й **не афілійований** з автором
  оригінальної нейромережі [patriotyk](https://github.com/patriotyk); див.
  [[FAQ]] і [README](https://github.com/Karnemorkon/holos-tts-core/blob/main/README.md).
