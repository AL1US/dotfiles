# Niri

Конфигурация композитора **Niri** (`config.kdl`) для двух мониторов с акцентом на плавный внешний вид, vim-подобную навигацию и интеграцию с Noctalia.

## Особенности

- **Ввод и раскладка:**
  - `us,ru`, переключение по `Super + Space`, `CapsLock` переназначен на `Ctrl` (`ctrl:nocaps`), включён `numlock`;
  - `focus-follows-mouse`, тачпад с `tap` и `natural-scroll`.
- **Мониторы:**
  - слева `HDMI-A-1` (`1440×900@59.887`, `x=0 y=0`);
  - справа `DVI-D-1` (`1920×1080@60`, `x=1440 y=0`).
- **Внешний вид:**
  - `gaps 12`, скругление углов `geometry-corner-radius 12`, мягкие тени и фокус-рамка `1.5px`;
  - прозрачность окон: `0.90` для активного окна и `0.85` для остальных;
  - курсор `Minecraft-Dungeons` (размер `24`).
- **Автозапуск и правила окон:**
  - `spawn-at-startup "noctalia"` и сервер `niri-connect`;
  - плавающие окна для `Picture-in-Picture` в Firefox и виджета `dev.niri.connect.desktop`.
- **Хоткеи (`Mod` = Super):**
  - приложения: `Mod+T` (Kitty), `Mod+D` (Rofi), `Mod+B` (Firefox), `Alt+O` (Obsidian), `Alt+P` (VS Code), `Alt+M` (Yandex Music);
  - навигация: `Mod+H/J/K/L` (фокус), `Mod+Ctrl+H/J/K/L` (перемещение), `Mod+Shift+H/J/K/L` (мониторы), `Mod+U/I` и `Mod+1..9` (воркспейсы);
  - колонки: `Mod+R` (ширина), `Mod+F` / `Mod+Shift+F` (максимизация / fullscreen), `Mod+W` (табы), `Mod+V` (floating);
  - скриншоты: `Print` (область), `Ctrl+Print` (экран), `Alt+Print` (окно).
