# Dotfiles (Arch Linux + Niri)

В основном все конфиги настраивал ИИ, я просто подогнал под свои требования.  
Сохранил чисто для себя — если хотите, можете протестить, но совместимость гарантируется только под мою систему (**Arch Linux + Niri + Noctalia**).

## Подробные описания

- [**GRUB + Matrix Theme**](grub/README.md) — тема с красной/синей таблеткой для Arch Linux и Windows, настройки `/etc/default/grub`
- [**Neovim**](.config/nvim/README.md) — IDE-конфиг с прозрачностью, LSP, NERDTree (навигация как в Yazi), полной поддержкой русской раскладки и шпаргалкой `:dock`
- [**Niri**](.config/niri/README.md) — конфиг композитора под 2 монитора, скругления, прозрачность, курсор `Minecraft-Dungeons` и бинды

## Остальные директории

- `.config/noctalia/` — конфигурация и тема **Noctalia Shell**
- `.config/kitty/` — настройки и темы терминала **Kitty**
- `.config/fish/` и `.zshrc` — конфиги **Fish** и **Zsh**
- `.config/gtk-3.0/`, `.config/gtk-4.0/`, `.icons/` — темы GTK3/GTK4 и курсоры
- `.config/git/` — пользовательские настройки **Git**
- `.local/share/` — локальные ярлыки и ресурсы

## Примечание

Перед копированием конфигов на другую машину проверьте пути с `/home/alius/`, настройки мониторов в `.config/niri/config.kdl` и параметры GRUB в `grub/`.
