# Configuring ThemeSaver

```
#  ______  ____        ____                       ___
# /\__  _\/\  _`\     /\  _`\                   /'___\ __
# \/_/\ \/\ \,\L\_\   \ \ \/\_\    ___     ___ /\ \__//\_\     __
#    \ \ \ \/_\__ \    \ \ \/_/_  / __`\ /' _ `\ \ ,__\/\ \  /'_ `\
#     \ \ \  /\ \L\ \   \ \ \L\ \/\ \L\ \/\ \/\ \ \ \_/\ \ \/\ \L\ \
#      \ \_\ \ `\____\   \ \____/\ \____/\ \_\ \_\ \_\  \ \_\ \____ \
#       \/_/  \/_____/    \/___/  \/___/  \/_/\/_/\/_/   \/_/\/___L\ \
#                                                              /\____/
#                                                              \_/__/
# By RPICoder
```

<hr>

The config file for themesaver is stored at `~/.config/ThemeSaver/config.env`. If you ever the lose the file you will find the original at `~/.themesaver/config.env`. 

Themesaver is made to save and load rice and it would be ironic if you could even rice the Ricing app so almost everything about themesaver is customizable. You can control the color scheme, the color of the icons, the desktop icon, if you want the corners rounded or not, the font and font size, and the config folders you want to save. 

<hr>

## Changing Color Scheme

The Theme part of the config file lets you change the color scheme. Just uncomment the lines of the theme you want.
```

# ========= The OG =========
background-color='#F78914'
text-color='#F78914'
button-background-color='#ffffff'
icon-pack='OG'

# ========= NORD THEME =========
# background-color='#3B4252'
# button-background-color='#88C0D0'
# text-color='#D8DEE9'
# icon-pack='Nord' 

# ========= NORD LIGHT =========
# background-color='#D8DEE9'
# button-background-color='#88C0D0'
# text-color='#D8DEE9'
# icon-pack='Nord-Light' 

# ========= DRACULA =========
# background-color='#44475a'
# button-background-color='#bd93f9'
# text-color='#f8f8f2'
# icon-pack='Dracula'

========= GRUVBOX =========
background-color='#3c3836'
button-background-color='#d79921'
text-color='#fbf1c7'
# icon-pack='Gruvbox'

========= GRUVBOX LIGHT =========
background-color='#f2e5bc'
button-background-color='#504945'
text-color='#fbf1c7'
icon-pack='Gruvbox-Light'
```

There is a sperate section if you want custom colors and custom icons. Just uncomment the stuff you need to change and see the change.

```
# ========= CUSTOM COLORS =========
# background-color=''
# button-background-color=''
# text-color=''
# If you want different icon colors uncomment the below lines
# icon-pack='Custom'
# icon-color='#fbf1c7' #Defaults to #ffffff if not provided

```

<hr>

## Customizing The Fonts and Corners
You can change the font, font size and if you want the corners of the buttons and borders rounded or not. 

```
# ========= FONT STYLING =========
button-border-radius='0px' # Use 0px if you dont want rounded borders
text-style='Bold'
font-size='12pt'
font-name='Ubuntu'
```

<hr>

## Customizing Config Folders
If you want to customize which config folders are saved with the app or you have a new app and need to save its configs.

```
# ========= CONFIG FOLDERS =========
FolderPath='~/.themesaver' 
Xfce = ['xfce4-desktop', 'xfwm4', 'xsettings']
LXDE = ['lxsession', 'lxterminal', 'lxpanel', 'pcmanfm']
KDEConf = ['plasma-org.kde.plasma.desktop-appletsrc ', 'plasmarc', 'plasmashellrc', 'kdeglobals', 'kwinrc', 'kwinrulesrc', 'lattedockrc', 'latte', 'dolphinrc', 'ksmserverrc', 'kcminputrc', 'kglobalshortcutsrc', 'klipperrc', 'konsolerc', 'kscreenlockerrc', 'krunnerrc', 'Kvantum', 'autostart']
KDELocal = ['color-schemes', 'kfontinst', 'plasma']
Plank = ['theme', 'position', 'alignment']
Configs = ['rofi', 'gtk*', 'xfce4', 'alacritty', 'conky', 'autostart', 'autostart-script', 'picom', 'picom.conf', 'starship.toml', 'dunst']

```