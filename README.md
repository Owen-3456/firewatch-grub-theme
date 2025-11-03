# Firewatch GRUB Theme
This theme is a fork of vinceliuice's [Stylish Theme](https://github.com/vinceliuice/grub2-themes) with the background image replaced by a Firewatch themed wallpaper.

## Installation
### 1. Clone the repo

```bash
git clone https://github.com/Owen-3456/firewatch-grub-theme.git /usr/share/grub/themes/firewatch
```
### 2. Edit GRUB configuration file

```bash
sudo nano /etc/default/grub
```

Add, or uncomment and edit:

```bash
GRUB_THEME="/usr/share/grub/themes/firewatch/theme.txt"
```

### 3. Regenerate config:

```bash
sudo grub-mkconfig -o /boot/grub/grub.cfg
```
