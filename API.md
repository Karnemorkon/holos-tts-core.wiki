# API

Базовий URL: `http://localhost:8004`. Автентифікації немає. Тіло запитів і
відповідей — JSON, якщо не вказано інше. Повний довідник із полями й кодами
помилок: [docs/API.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/API.md).

Ліміти тексту рахуються в **Unicode code points**, не в байтах. Типово 50000:
`HOLOS_MAX_TEXT_CHARS` — для стрімінгових шляхів, `HOLOS_MAX_NONSTREAM_CHARS` —
для шляхів із повним аудіо в пам’яті; `0` = без ліміту.

## Ендпоінти

| Метод | Шлях | Призначення |
|---|---|---|
| `GET` | `/healthz` | статус, версія, голоси, ліміти, можливості |
| `GET` | `/api/voices` | пресети й клоновані голоси |
| `POST` | `/api/synthesize` | одиночний синтез → WAV/base64 |
| `POST` | `/api/synthesize_dialogue` | мульти-спікерний синтез → WAV/base64 |
| `POST` | `/api/verbalize` | перевірка вербалізації тексту |
| `POST` | `/v1/audio/speech` | OpenAI-сумісний синтез (WAV/PCM, стрім) |
| `WS` | `/api/ws/synthesize` | потоковий синтез PCM16-чанками або WAV-експорт |
| `GET` | `/api/exports/{id}` | віддача тимчасового WAV-експорту (`Range` підтримується) |
| `POST` | `/api/voices` | зберегти клон голосу з WAV (`audio_base64`) |
| `DELETE` | `/api/voices/{name}` | видалити клон |
| `GET/POST` | `/api/stress-user` | переглянути / додати запис словника наголосів |
| `DELETE` | `/api/stress-user/{word}` | видалити запис словника |

## `POST /api/synthesize`

```bash
curl -s -X POST http://localhost:8004/api/synthesize \
  -H 'Content-Type: application/json' \
  -d '{"text":"Привіт, світе!","voice":"Жіноче контральто · доросле · темне"}' \
  | python3 -c 'import sys,json,base64; open("out.wav","wb").write(base64.b64decode(json.load(sys.stdin)["audio_base64"]))'
```

Поля: `text` (обов’язкове, мінімум 10 code points), `voice`, `speed`
(`0.25–4.0`), `auto_verbalize` (`neural`/`rule`/`off`, legacy `true`/`false`),
`raw_stress` (`bool`), `format` (лише `wav`). Відповідь: `format`, `sample_rate`,
`duration_sec`, `voice`, `text`, `verbalized_text`, `audio_base64`.

## `POST /api/synthesize_dialogue`

```bash
curl -s -X POST http://localhost:8004/api/synthesize_dialogue \
  -H 'Content-Type: application/json' \
  -d '{"segments":[
        {"text":"Привіт, я Олена.","voice":"Жіноче контральто · доросле · темне"},
        {"text":"Привіт, я Іван.","voice":"Чоловічий баритон · зрілий · теплий","start_offset_ms":1200}
      ]}'
```

`segments` — 1…200 реплік із полями `text`, `voice`, `speed`,
`auto_verbalize`, `raw_stress`, `start_offset_ms` (0…600000). Без
`start_offset_ms` репліка йде послідовно; перекриття змішуються (поліфонія).
Сумарний текст — до 50000 code points типово.

## `POST /v1/audio/speech` (OpenAI)

Підходить для клієнтів зі зміною `base_url` (SillyTavern, OpenWebUI, LibreChat).

```bash
curl -s -X POST http://localhost:8004/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"model":"tts-1","input":"Привіт!","voice":"Жіноче контральто · доросле · темне","response_format":"wav"}' \
  -o speech.wav
```

- `input` — текст; `voice` — назва пресета/клону або OpenAI-ім’я (`alloy`, `echo`,
  `fable`, `onyx`, `nova`, `shimmer` мапляться позиційно на перші 6 голосів
  каталогу).
- `response_format`: `wav` (типово) або `pcm`; `mp3` не підключено (400).
- `speed`: 0.25–4.0; `stream: true` вмикає chunked-відповідь.
- `model` приймається й ігнорується.

## `WS /api/ws/synthesize`

Перший кадр — JSON-конфіг, далі бінарні PCM16-чанки (24 кГц, mono), фінальний
текстовий кадр — `{"done": true, "sample_rate": 24000, "duration_sec": ...}`.

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect('ws://localhost:8004/api/ws/synthesize') as ws:
        await ws.send(json.dumps({'text': 'Привіт! Це потоковий синтез мови.',
                                  'voice': 'Жіноче сопрано · доросле · тепле'}))
        with open('stream.pcm', 'wb') as f:
            async for msg in ws:
                if isinstance(msg, bytes):
                    f.write(msg)
                else:
                    print(json.loads(msg))

asyncio.run(main())
```

Підтримується діалог: замість `text` — `{"dialogue": true, "segments": [...]}`;
надсилається прогрес `{"progress": {"phase": "segment", "current": 2, "total": 3}}`.
З `"export": true` сервер пише WAV на диск (`HOLOS_EXPORT_DIR`) і повертає
`{"done": true, "export": {"id", "url", "filename", "bytes"}}`; Web UI використовує
це для діалогів і довгих текстів (>5000 code points). `start_offset_ms` у WS
працює лише з `export: true`.

## Клонування голосу

```bash
# WAV → клон (назва: 1–40 символів, \w, пробіли, дефіс; не можна займати імена пресетів)
curl -s -X POST http://localhost:8004/api/voices \
  -H 'Content-Type: application/json' \
  -d "{\"name\":\"Мій голос\",\"audio_base64\":\"$(base64 -w0 sample.wav)\"}"
```

WAV PCM16/24/32 або float32, будь-яка частота/канали, ≤60 с і ≤16 МБ (енкодер
бере перші ~30 с і ресемплить у 24 кГц). Ембеддінг зберігається як
`$HOLOS_SPEAKERS_DIR/<name>.npy` (`float32[256]`, сумісний із HolosTTS-hybrid).
Клон одразу доступний у `voice`; повторне збереження перезаписує. Видалення —
`DELETE /api/voices/{name}`. Не клонуйте чужі голоси без згоди.

## Наголоси користувача

```bash
curl -s http://localhost:8004/api/stress-user
curl -s -X POST http://localhost:8004/api/stress-user \
  -H 'Content-Type: application/json' -d '{"word":"ка+ва"}'
curl -s -X DELETE "http://localhost:8004/api/stress-user/$(python3 -c 'import urllib.parse;print(urllib.parse.quote("ка+ва", safe=""))')"
```

Записи мають пріоритет над `stress.trie`, застосовуються одразу після зміни.
Якщо `HOLOS_STRESS_USER` не задано — `503`.

## Помилки

| Код | Коли |
|---|---|
| `400` | невалідні поля, перевищення ліміту, `mp3`, видалення пресета, невалідний наголос |
| `404` | невідомий голос/клон/експорт/слово, `audio_base64` у `/api/synthesize` |
| `416` | некоректний `Range` у `/api/exports/{id}` |
| `500` | помилка синтезу/моделі (див. логи) |
| `503` | вимкнено збереження голосів або словника наголосів |
