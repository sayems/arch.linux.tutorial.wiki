#### Alsa install

```bash
$ sudo pacman -S alsa-utils alsa-plugins alsa-lib pulseaudio-alsa
$ sudo pacman -S pavucontrol pulseaudio
```

#### Open sound manager
```bash
$ alsamixer
```

#### Toggle mute
```bash
$ amixer -q set Master toggle
```
#### Volume Down
```bash
$ amixer -q set PCM 2- unmute
```
#### Volume Up
```bash
amixer -q set PCM 2+ unmut
```
