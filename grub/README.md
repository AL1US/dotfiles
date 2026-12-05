# GRUB + Matrix Theme

![GRUB Matrix Morpheus](../assets/grub-matrix.jpg)

Конфиг `/etc/default/grub` и тема `Matrix` (красная таблетка — Arch Linux, синяя — Windows).

- **Основа темы:** [Matrix-Morpheus-GRUB-Theme](https://github.com/Priyank-Adhav/Matrix-Morpheus-GRUB-Theme)
- **Коллекция тем:** [Gorgeous-GRUB](https://github.com/Jacksaur/Gorgeous-GRUB)

## Что настроено в `default/grub`

- `GRUB_GFXMODE=1920x1080,auto` — нативное разрешение экрана для чёткой отрисовки темы
- `GRUB_THEME="/boot/grub/themes/Matrix/theme.txt"` — подключение темы
- `GRUB_DISABLE_SUBMENU=y` — убирает подменю `Advanced options`, чтобы Arch Linux и Windows шли подряд
- `GRUB_DISABLE_OS_PROBER=false` — автопоиск Windows

## Установка

```bash
sudo cp -r grub/themes/Matrix /boot/grub/themes/
sudo cp grub/default/grub /etc/default/grub
sudo chmod -x /etc/grub.d/30_uefi-firmware /etc/grub.d/31_efi_bootnext
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

> `chmod -x` для `30_uefi-firmware` и `31_efi_bootnext` убирает из меню лишние пункты без иконок. В UEFI всегда можно зайти клавишей материнской платы или из консоли GRUB (`c` → `fwsetup`).
