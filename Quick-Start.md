# Швидкий старт

## Docker (рекомендовано)

Потрібні Docker + Compose і щонайменше **2 ГБ RAM** (типово ~1.1 ГБ RSS із
neural-вербалізатором; rule-only — ~468 МБ).

```bash
git clone https://github.com/Karnemorkon/holos-tts-core.git
cd holos-tts-core
docker compose up -d
curl http://localhost:8004/healthz
```

- Web UI: <http://localhost:8004/>
- Сервіс `downloader` при першому запуску завантажує моделі (~0.8 ГБ) у volume
  `holos_core_models`; наступні старти миттєві. Він також завжди освіжає каталог
  голосів (~21 КБ).
- Клони голосів зберігаються в `holos_core_speakers` і переживають перестворення
  контейнера.

Ознака готовності `/healthz`:

```json
{"status":"ok","engine":"holos-tts-core-native","version":"0.8.12","voices":17,"verbalizer":"neural+rule","stress":"dictionary-accentor","streaming":true,"cloning":true}
```

Перший синтез:

```bash
curl -s -X POST http://localhost:8004/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"input":"Привіт, світе! Це тест синтезу мовлення українською.","voice":"Жіноче контральто · доросле · темне"}' \
  -o out.wav
```

### Готовий образ із Docker Hub

Образ `morkon06/holostts-core:0.8.12` (і `latest`) не містить моделей. У
`docker-compose.yml` замініть блок `build:` на `image: morkon06/holostts-core:0.8.12`
— сервіс `downloader` лишається й довантажить моделі. Деталі, ліміти CPU/RAM і
приклади для готового volume — у [[Configuration]].

## Портативні збірки

Готові файли — у [Releases](https://github.com/Karnemorkon/holos-tts-core/releases):
AppImage й tar.gz для Linux x64, setup.exe і zip для Windows x64. Моделі
довантажуються при першому запуску. Вимоги, команди й особливості DE — у
[[Portable-Builds]].

## Зібрати з джерела

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DHOLOS_WITH_ORT=ON -DHOLOS_WITH_SERVER=ON -DHOLOS_WITH_VERBALIZER=ON \
  -DHOLOS_ORT_ROOT=/opt/ort-1.31.0
cmake --build build --parallel
```

Потрібні ONNX Runtime 1.31, sentencepiece, Drogon, marisa-trie, utf8proc, PCRE2,
nlohmann_json. Повний список, тести й Tauri-збірка — у [[Building-and-Testing]].

## Далі

- [[API]] — ендпоінти й приклади
- [[Models-and-Voices]] — звідки моделі та як клонувати голос
- [[Troubleshooting]] — якщо щось не запускається
