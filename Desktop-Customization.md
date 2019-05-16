One of the best thing that I love about Linux desktop is the ability to tweak and customize anything you want. 

This is a quick guide for installing and configuring **[i3](https://wiki.archlinux.org/index.php/I3)** Tiling Window Manager. i3 is a very popular window manager that automatically tiles windows and manage those tiles across multiple virtual desktops.

You have two major choices for configuration in i3. You can have the files in a dot folder (such as `/home/user/.i3/`) or in the .config folder (`/home/user/.config/i3/`). It does not really matter which you use, but in this tutorial I will be referring to the `.config` approach.

&nbsp;

## Table of contents

- [Configure Albert](#albert)
- [LXDE Customization](#lxde-customization )


&nbsp;

Dependencies
--
Install the following application in your system:
- [X resources](https://wiki.archlinux.org/index.php/x_resources) - Configuration dotfile
- [Gucharmap](https://www.archlinux.org/packages/extra/x86_64/gucharmap/) - Font Awesome icon viewer
- [Nerd Fonts Complete](https://aur.archlinux.org/packages/nerd-fonts-complete/) - Font
- [Font Awesome](https://www.archlinux.org/packages/?sort=&q=font+awesome&maintainer=&flagged=) - Font
- [Source Code Pro](https://www.archlinux.org/packages/extra/any/adobe-source-code-pro-fonts/) - Font
- [i3-gaps](https://github.com/Airblader/i3) - Window tiling manager
- [jsoncpp](https://www.archlinux.org/packages/extra/x86_64/jsoncpp/) - Polybar dependency
- [polybar](https://github.com/jaagr/polybar) - A Better status bar for your Linux system
- [jgmenu](https://github.com/johanmalm/jgmenu) - jgmenu is a small menu application for Linux/BSD.
- rxvt-unicode - Customizable terminal emulator
- Ranger - Text-based file manager that run in the shell and navigation is similar to vim key bindings.
- Dmenu - Fast and lightweight dynamic menu for X
- Rofi - Window switcher, run dialog, ssh-launcher
- Conky - System monitor software for the X Window System
- Nitrogen - View and set wallpaper
- Dunst - Notification Daemons
- Albert - Quick Launcher
- Compton - Standalone compositor
- [Mate power manager](https://www.archlinux.org/packages/community/x86_64/mate-power-manager/)
- Lxappearance - Theme switcher for icons, fonts, etc
- Arc-theme - Flat theme




&nbsp;

Installation
--

###### Install pacman packages
```
sudo pacman -Syu i3-gaps ttf-font-awesome awesome-terminal-fonts \
otf-font-awesome adobe-source-code-pro-fonts jsoncpp jgmenu ranger \
dmenu rofi conky nitrogen dunst albert compton mate-power-manager
```

###### Install aur packages with **`yay`**
```
yay -S nerd-fonts-complete
yay -S polybar
```

###### 

&nbsp;


I3 configuration
--

When you install i3, it gives you a choice of using the defaults or setting it up yourself. If you are a beginner, I recommend using the defaults, which includes a  **mod key**  of  Alt. You use the mod key in several keyboard shortcuts, such as when you move windows or resize them.

&nbsp;

### Polybar
```
mkdir -p ~/.config/polybar
touch ~/.config/polybar/config
touch ~/.config/polybar/polyrun.sh
chmod +x ~/.config/polybar/config
chmod +x ~/.config/polybar/polyrun.sh
```

For more information, visit [polybar wiki page](https://github.com/jaagr/polybar/wiki)

&nbsp;

#### Albert
* Open the terminal and type `albert`, and then ten press `enter` to configure the hotkey, themes, etc.
* Open the i3 configuration file and comment out the line containing dmenu: `vim ~/.config/i3/config`
* Add the line `albert &at` the end of the file `vim ~/.config/polybar/launch.sh`
* Remove the alsa the Polybar panel: `vim ~/.config/polybar/config`
* Restart the i3: `Super + shift + r`


#### Albert Extensions

|           |        Command        |
|-----------|:---------------------:|
| Lock      |                       |
| Log out   | `i3-msg exit`         |
| Suspend   | `systemctl suspend`   |
| Hibernate | `systemctl hibernate` |
| Restart   | `systemctl reboot`    |
| Shut down | `systemctl poweroff`  |

&nbsp;

## Using i3

Here are the keyboard command to use i3. They might seem complicated and hard to use at first, but with time they become second nature. When I was using Ubuntu on my friends laptop, I found myself tapping  Alt + Enter  for a terminal. Remember, if you stuck with the defaults,  Mod  is  Alt.

**Mod + Enter**

This opens a terminal.

**Mod + Arrow Keys**

This selects a window, kind of like Alt Tab.

**Mod + Shift + Arrow Keys**

This moves the selected window.

**Mod + Shift + Space**

This floats the window. Move with  Alt drag, resize with  Alt right click drag.

**Mod + R**

This enters resize mode. Resize using the arrow keys, exit with  Enter.

Another useful method to resize windows is  Alt + right click drag.

**Mod + H**

This sets the layout mode to horizontal. New windows tile left and right.

**Mod + V**

This sets the layout mode to vertical. New windows tile up and down.

**Mod + W**

This sets the layout mode to tabs. New windows are tabbed.

**Mod + S**

This sets the layout mode to stacked. New windows are stacked.

&nbsp;

## Configuring

`.config/i3/config`  is the file that controls the window manager. Here, you define startup applications, custom keyboard shortcuts, and layout rules. If you use i3bar, this is where you configure it.

&nbsp;

### Useful snippets

Place these at the end of the file (`.config/i3/config`). Exec means run command.

Set a background with  [feh](https://wiki.archlinux.org/index.php/feh)

```bash
exec feh --bg-scale /path/to/your/image.png  

```

Restore set background (chosen with gui) using  [nitrogen](https://wiki.archlinux.org/index.php/nitrogen)

```bash
exec nitrogen --restore  

```

Start  [compton](https://wiki.archlinux.org/index.php/Compton)  for window effects

```bash
exec --no-startup-id compton  

```

Open dmenu desktop (application search) with the super key

```bash
bindsym Super_L exec i3-dmenu-desktop  

```

Lock the screen with  Control+Alt+L

```bash
bindsym Control+Mod1+l exec i3lock  
```

Bind your audio keyboard keys to change volume and pause/play

```bash
bindsym XF86AudioRaiseVolume exec amixer -q set Master 5%+ unmute  
bindsym XF86AudioLowerVolume exec amixer -q set Master 5%- unmute  
bindsym XF86AudioMute exec amixer -q set Master mute  
bindsym XF86AudioPlay exec playerctl play-pause  
bindsym XF86AudioNext exec playerctl next  
bindsym XF86AudioPrev exec playerctl previous  
```

&nbsp;


### LXDE Customization

You can change GTK settings with  [lxappearance](https://wiki.lxde.org/en/LXAppearance). If you need to choose a theme, check out [**`Adapta-gtk-theme`**](https://github.com/adapta-project/adapta-gtk-theme), [**`Papirus`**](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) and [**`Capitaine cursors`**](https://github.com/keeferrourke/capitaine-cursors)

Run the following command to install [**`Adapta-gtk-theme`**](https://github.com/adapta-project/adapta-gtk-theme), [**`Papirus`**](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme) and [**`Capitaine cursors`**](https://github.com/keeferrourke/capitaine-cursors)
```
sudo pacman -S adapta-gtk-theme papirus-icon-theme capitaine-cursors
```
Now open **`Customize Look and Feel`** application with **Rofi** or **Albert**

![alt text](https://wiki.lxde.org/en/images/1/11/LXappearance.png "Logo Title Text 1")

- Select `Adapta-Nokto-Eta` from **Widget** tab
- Select `Papirus-Dark` from **Icon Theme** tab
- Select `Capitaine Cursors` from **Mouse Cursor`** tab
- Now **Apply** and **Close**

**Note**: You will need to **Log Out** to see the change.


&nbsp;

## Bars

Bars are what you use to see info on your system, and in some cases launch apps and change settings. The default bar is i3bar with i3status, so that is not included here. If you want the same look as the screenshots, the files are linked.

&nbsp;

### Lemonbar

![alt text](http://i.imgur.com/ZSo85b2.png "Lemonbar")

Lemonbar is very configurable and is probably the most popular solution, but  has no clickable areas. To get this look, install  [lemonbar](https://wiki.archlinux.org/index.php/Lemonbar), and download  [the dots](https://github.com/CopperBadger/dotfiles/tree/master/dots/.i3/lemonbar-new).

To run lemonbar on startup, add

```bash
exec /path/to/i3_lemonbar.sh  

```

to your  `.config/i3/config`  file.

&nbsp;


## Wrapup

Have fun with i3! You can do some pretty cool stuff with it.