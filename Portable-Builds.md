# Портативні збірки

Готові файли — у [Releases](https://github.com/Karnemorkon/holos-tts-core/releases).
Усі збірки при першому запуску довантажують моделі (~0.8 ГБ) і не потребують
Docker. Детальні умови для конкретних DE — у
[docs/PORTABLE.md](https://github.com/Karnemorkon/holos-tts-core/blob/main/docs/PORTABLE.md).

| Платформа | Файл | Мінімум |
|---|---|---|
| Linux x64, GUI | `holos-tts-core-<версія>-x86_64.AppImage` | Debian 13+/Ubuntu 24.04+, glibc ≥ 2.39, WebKitGTK 4.1, FUSE2 |
| Linux x64 | `holos-tts-core-<версія>-linux-x64.tar.gz` | glibc ≥ 2.35 (Ubuntu 22.04+) |
| Windows x64 | `holos-tts-core-<версія>-windows-x64-setup.exe` / `-windows-x64.zip` | Windows 10/11 + Visual C++ Redistributable 2015–2022 |

Номери версій у прикладах нижче — `0.8.12`; підставте актуальний реліз.

## Linux AppImage (GUI)

```bash
chmod +x holos-tts-core-0.8.12-x86_64.AppImage
./holos-tts-core-0.8.12-x86_64.AppImage
```

- Відкриває нативне GTK3-вікно HolosTTS; моделі завантажуються в
  `${XDG_DATA_HOME:-~/.local/share}/holos-tts-core/models` із прогресом і кнопкою
  «Повторити» при помилці. Закриття вікна зупиняє сервер.
- Потрібні системний **WebKitGTK 4.1** (`libwebkit2gtk-4.1-0`) і **FUSE2**
  (`libfuse2t64` / `fuse2` / `fuse-libs`). WebKit/GTK/GStreamer всередину
  AppImage не пакуються.
- Без FUSE: `APPIMAGE_EXTRACT_AND_RUN=1 ./holos-tts-core-0.8.12-x86_64.AppImage`.
- `HOLOS_PORT` фіксує порт (типово вільний), `XDG_DATA_HOME` змінює каталог даних.
- Логи: `~/.local/share/holos-tts-core/logs/sidecar.log`.
- В UI кнопка збереження WAV використовує нативний діалог Tauri; у звичайному
  браузері — `showSaveFilePicker()` (де підтримується) або звичайне завантаження.

Особливості середовищ:

- **GNOME / Cinnamon / XFCE** — звичайне GTK3-вікно (1100×780, мінімум 720×560),
  системний файловий діалог.
- **LXQt** — GTK-застосунок у Qt-сесії; без `zenity` діалог помилки AppRun може
  не з’явитися — запускайте з термінала.
- **Тайлові WM (i3/sway/Hyprland)** — додайте floating-правило для вікна HolosTTS.
- **Wayland + NVIDIA** — якщо порожнє вікно/артефакти:
  `WEBKIT_DISABLE_DMABUF_RENDERER=1 ./holos-tts-core-0.8.12-x86_64.AppImage`.
- **NixOS** — через `appimage-run` або `APPIMAGE_EXTRACT_AND_RUN=1`.

## Linux tar.gz

```bash
tar xzf holos-tts-core-0.8.12-linux-x64.tar.gz
cd holos-tts-core
./download-models.sh
./holos-tts.sh          # UI: http://127.0.0.1:8004/
```

Моделі та клони лежать у `models/` і `speakers/` поруч із лаунчером — каталог
можна переносити цілком.

## Windows x64

### Інсталятор NSIS

```powershell
.\holos-tts-core-0.8.12-windows-x64-setup.exe
```

Ставить застосунок у `%LOCALAPPDATA%\HolosTTS\`, створює ярлики й запускає GUI.
DLL ONNX Runtime лежать **поруч із** `holos-tts.exe` і `holos-server.exe`, тому
старі `onnxruntime.dll` із `PATH`/робочого каталогу не підхоплюються. Логи —
`%LOCALAPPDATA%\holos-tts\logs\sidecar.log`.

### Портативний ZIP

```powershell
Expand-Archive holos-tts-core-0.8.12-windows-x64.zip -DestinationPath .
cd holos-tts-core
powershell -ExecutionPolicy Bypass -File download-models.ps1
holos-tts.bat
```

### Faugus / Wine (експериментально)

Якщо після оновлення лишається помилка `API version [31] ... 1.17.1`, створіть
чистий префікс або приберіть старий `onnxruntime.dll` із `drive_c`: setup кладе
ORT 1.31 поруч з exe, і саме він має завантажуватися.

## Діагностика

| Симптом | Що зробити |
|---|---|
| Вікно не відкривається | запустити з термінала; перевірити `sidecar.log`, WebKitGTK 4.1, FUSE2 |
| `error loading libfuse.so.2` | встановити FUSE2 або `APPIMAGE_EXTRACT_AND_RUN=1` |
| Порожнє вікно / артефакти (Wayland+NVIDIA) | `WEBKIT_DISABLE_DMABUF_RENDERER=1` |
| Моделі не завантажуються | кнопка «Повторити», перевірити мережу/HF, логи |
| Порт зайнятий | задати інший `HOLOS_PORT` |
| Немає звуку | перевірити PipeWire/PulseAudio і вибраний вихід |
| `The requested API version [31] ... 1.17.1` (Windows) | перевстановити свіжий setup; прибрати старий каталог/`onnxruntime.dll` |

Більше — [[Troubleshooting]] і [[Configuration]].
