_Note: Arch Linux ships with GCC prerelease which is not supported by the Pale Moon project._

### Dependencies:

_B denotes build-time dependencies, and R denotes run time dependencies._
```
alsa-lib (B, R)
dbus-glib (B, R)
desktop-file-utils (B, R)
gtk2 (B, R)
libxt (B, R)
mime-types (B, R)
nss (B, R)
autoconf2.13 (B)
curl (B)
fontconfig (B)
freetype2 (B)
git (B)
gstreamer0.10 (B)
gstreamer0.10-bad-plugins (B)
gstreamer0.10-base-plugins (B)
gstreamer0.10-ffmpeg (B)
gstreamer0.10-good-plugins (B)
gstreamer0.10-ugly-plugins (B)
iw (B)
libidl2 (B)
libnotify (B)
mesa (B)
pkg-config (B)
python2 (B)
unzip (B)
yasm (B)
zip (B)
hunspell (optional) – spell checker and morphological analyser.
hyphen (optional) – library for hyphenation and justification.
libpulse ( (B, R only if enabled by your .mozconfig)optional) – PulseAudio audio driver.
networkmanager (optional) – Location detection via available WiFi networks.
```

### Installing the dependencies:
```
pacman -Syu --needed base-devel zip unzip freetype2 fontconfig pkg-config \
    gtk2 dbus-glib iw libidl2 python2 mercurial alsa-lib curl libnotify libxt \
    mesa autoconf2.13 yasm wireless_tools gstreamer0.10 \
    gstreamer0.10-base-plugins libpulse
```

### Arch Linux oddities: 
Arch Linux by default has python 3, and autoconf 2.69 installed. To work around this in your .mozconfig add:
```
mk_add_options PYTHON=/usr/bin/python2
mk_add_options AUTOCONF=autoconf-2.13
```

Due to Arch Linux defaulting to python 3 starting the build by doing 'mach build' is impossible, you can remedy this by appending python2 to 'mach build'.
```
python2 mach build
```

**If you get some error related to permissions, you can correct that by executing:**
```
chmod -R +x build/autoconf/* python/*
find . -name '*.sh' -exec chmod +x {} \;
```