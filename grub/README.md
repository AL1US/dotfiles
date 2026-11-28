# GRUB + Matrix Theme

Конфиг `/etc/default/grub` и тема `Matrix` (красная/синяя таблетка для Arch Linux и Windows).

## Ключевые настройки в `default/grub`

- `GRUB_GFXMODE=1920x1080,auto` — явное разрешение 1920x1080 для корректной отрисовки темы
- `GRUB_THEME="/boot/grub/themes/Matrix/theme.txt"` — путь к теме
- `GRUB_DISABLE_SUBMENU=y` — отключает подменю `Advanced options`, чтобы Arch Linux и Windows шли подряд (переключение по Вверх/Вниз)
- `GRUB_DISABLE_OS_PROBER=false` — включён поиск Windows

## Установка на новую систему

```bash
sudo cp -r grub/themes/Matrix /boot/grub/themes/
sudo cp grub/default/grub /etc/default/grub
sudo chmod -x /etc/grub.d/30_uefi-firmware /etc/grub.d/31_efi_bootnext
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

> Примечание: `chmod -x` для `30_uefi-firmware` и `31_efi_bootnext` убирает из меню лишние пункты без иконок, оставляя только Arch Linux и Windows. В BIOS/UEFI всегда можно зайти кнопками материнской платы или из консоли GRUB (`c` → `fwsetup`).
