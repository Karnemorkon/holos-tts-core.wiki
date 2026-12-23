# Моделі та голоси

## Звідки моделі

- Ваги й бандл `holos-onnx`: **[Morkon/holos-native-models](https://huggingface.co/Morkon/holos-native-models)**
  (повний репозиторій ~1.8 ГБ; типовий набір — ~0.6–0.8 ГБ).
- Каталог голосів: окремий датасет
  **[Morkon/holos-voices-uk-cc0](https://huggingface.co/datasets/Morkon/holos-voices-uk-cc0)**
  (`onnx/voices.npz`; 17 CC0-голосів, 24 кГц).

Типовий формат — багатоетапний бандл `holos-onnx`:

```text
models/
  holos-onnx/{holos_onnx.json, encoder.onnx, prosody.onnx,
              decoder.onnx, decoder_window.onnx, source.onnx, voices.npz}
  stress.trie
  accentor-lite.onnx
  voice_encoder.onnx
  verbalizer/gemma-int8/...
  stress_user.txt        (словник наголосів користувача, опційно)
```

Legacy-формат (`holos_cpu_int8.onnx`, `vocab.json`, `voices.json`, опційно
M2M100-вербалізатор) підтримується через `--format legacy` / `HOLOS_MODEL_FORMAT=legacy`.
Деталі, розміри й примусове перезавантаження — у
[docs/MODELS.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/MODELS.md).

## Завантаження

```bash
# Універсальний Python-скрипт (потрібен лише для завантаження)
pip install huggingface_hub
python3 scripts/download_models.py --out models --format bundle

# Без Python — shell-скрипт із tar.gz-збірки або репозиторію
HOLOS_MODELS_DIR="$PWD/models" packaging/linux/download-models.sh
```

- У Docker це робить сервіс `downloader`; у портативних збірках — при першому
  запуску (AppImage/NSIS) або `download-models.sh` / `download-models.ps1`.
- Скрипт довантажує лише відсутні файли, але **завжди** освіжає `voices.npz`
  (каталог голосів) і оновлює відповідний рядок у `holos-onnx/SHA256SUMS`.
- Примусово все: `python3 scripts/download_models.py --out models --force`.
- Публічні репозиторії, токен не потрібен.

## Голоси

Пресети мають українські описові назви; точний список завжди в
`GET /api/voices`. Назви чутливі до регістру, пробілів і розділювача `·`.
Старі `Speaker_*` більше не працюють — див.
[docs/MIGRATION.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/MIGRATION.md).

```bash
curl -s http://localhost:8004/api/voices
```

OpenAI-імена `alloy`, `echo`, `fable`, `onyx`, `nova`, `shimmer` мапляться
позиційно на перші 6 голосів каталогу; для контрольованого тембру краще передавати
повну назву.

## Клонування голосу

- UI: картка **«Клонування голосу з WAV»** — вибрати WAV, ввести назву, зберегти.
- API: `POST /api/voices` із `{name, audio_base64}`; клон одразу доступний як
  `voice`; `DELETE /api/voices/{name}` видаляє.
- Обмеження: WAV PCM16/24/32 або float32, ≤60 с, ≤16 МБ; назва `^[\w -]{1,40}$`
  (Unicode), не можна займати імена пресетів.
- Енкодер бере перші ~30 с, ресемплить у 24 кГц і зберігає
  `$HOLOS_SPEAKERS_DIR/<name>.npy` (`float32[256]`). У Docker — volume
  `holos_core_speakers`; моделі лишаються read-only.
- Енкодер ONNX int8; перший енролмент створює ORT-сесію ліниво (пік RSS ~+0.85 ГБ,
  потім звільняється), одночасні енролменти серіалізуються.
- **Етика:** не клонуйте чужі голоси без згоди.

## Ліцензії

- Ядро, сервер, UI, оптимізації — MIT.
- 17 пресетів голосів — CC0-1.0 (`Morkon/holos-voices-uk-cc0`).
- Нейромережа HolosTTS (ваги бандла) належить [patriotyk](https://github.com/patriotyk),
  MIT; проєкт не афілійований з автором.
- Вербалізатор `gemma-int8` — похідна Gemma 3 270M (© Google, Gemma Terms of Use)
  та `skypro1111/gemma-3-270m-uk-verbalizer`.
