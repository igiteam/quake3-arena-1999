# quake3-arena-1999
## Quake III Arena
A Quake III Arena port designed for running in vanilla JavaScript pre-ECMAScript 2015 (no WebAssembly). Simply open the link below, click the red icon, and select all the `PK3` files and `q3config.cfg` (optional); all files will be loaded and booted automatically. If you have the commercial version and you want to play it, you need to have the Point Release 1.32 version, this means than you need to have and select at least the following files: `pak0.pk3`, `pak1.pk3` and `pak4.pk3`. The multiplayer mode is not available in this project, for multiplayer check the original project link at the bottom of this document.

## Quake III Arena Webassembly
[https://igiteam.github.io/quake3-arena-1999/?demo](https://igiteam.github.io/quake3-arena-1999/?demo)

## Github Treeview
[https://treegit.macosxjs.com/?url=igiteam/quake3-arena-1999](https://treegit.macosxjs.com/?url=igiteam/quake3-arena-1999)

## Github Tree Api Direct JSON
[https://api.github.com/repos/igiteam/quake3-arena-1999/git/trees/main?recursive=1](https://api.github.com/repos/igiteam/quake3-arena-1999/git/trees/main?recursive=1)

## Base of the gameplay
[![Quake 3 Arena](https://raw.githubusercontent.com/igiteam/quake3-arena-1999/refs/heads/master/Quake3.jpg)](https://igiteam.github.io/quake3-arena-1999/?demo)

[![How 1999 Quake 3 Teaches Elite Software Engineering](https://img.youtube.com/vi/NeLkxuzCssA/maxresdefault.jpg)](https://ytembed.macosxjs.com/?TmVMa3h1ekNzc0E)

[![Quake III Arena – Intro + All Cinematics (4K quality)](https://img.youtube.com/vi/bKLYT-Wf_YM/maxresdefault.jpg)](https://ytembed.macosxjs.com/?YktMWVQtV2ZfWU0)

[![HOW TO ADD PLAYER MODELS TO QUAKE 3 ARENA](https://img.youtube.com/vi/BPFEi5ua6sU/maxresdefault.jpg)](https://ytembed.macosxjs.com/?QlBGRWk1dWE2c1U)

[![Blender how to rig model parts to a tag for Quake 3 Arena](https://img.youtube.com/vi/knIySzQ7OGo/maxresdefault.jpg)](https://ytembed.macosxjs.com/?a25JeVN6UTdPR28)

## WS11WineCX20.0.4 (MacOSX Big Sur 32bit)
[WS11WineCX20.0.4.tar.7z](https://github.com/vitor251093/porting-kit-engines/releases/download/wineskin/WS11WineCX20.0.4.tar.7z)

[![wine windows games on macosx](https://raw.githubusercontent.com/igiteam/igi1-macbook-3d-workstation/refs/heads/main/wine-engine-config.png)](https://github.com/igiteam/wine_engines)

---


## Reference Links

- [Quake III Arena](https://lrusso.github.io/Quake3/Quake3.htm)
- [Quake III Arena online demo](https://lrusso.github.io/Quake3/Quake3.htm?demo)

## How to use it:

Examples of loading local and online files can be found [here](https://github.com/lrusso/Quake3/blob/master/Quake3.htm#L131-L153) and [here](https://github.com/lrusso/Quake3/blob/master/Quake3.htm#L156-L167).

```js
embedQuake3({
  container: "game",
  files: event.target.files,
  cbStarted: function cbStarted() {
    pleaseWait.style.display = "none"
  },
})
```

| Parameter |            Type            | Required | Description            |
| :-------- | :------------------------: | :------: | :--------------------- |
| container |           string           |   yes    | Target element ID.     |
| files     | Array of Blobs or FileList |   yes    | PK3s and q3config.cfg. |
| cbStarted |          function          |    no    | Called on game start.  |

## Special keys:

| Action                | macOS Shortcut | Windows Shortcut | Safari Shortcut |
| :-------------------- | :------------: | :--------------: | :-------------: |
| Download q3config.cfg |  Command + P   |     Ctrl + P     |    Ctrl + P     |
| Fullscreen mode       |  Command + F   |     Ctrl + F     |    Ctrl + F     |

## Main differences with the original project:

- Removed CDN dependency.
- Removed cache flow in the LocalStorage.
- Fixed build so it can handle PK3 files dynamically.
- Fixed build so it can handle big files (the commercial version).

## Based on the work of:

https://github.com/inolen/quakejs



## Dev Environment

**Official White Wii Remote With Nunchuk — Tested And Working — £14.99**
[https://www.ebay.co.uk/itm/800847189353](https://www.ebay.co.uk/itm/800847189353)

**Infrared Sensor Bar USB for Wii Emulator Remote Motion Detection Setup — £6.69**
[https://www.ebay.co.uk/itm/227423830875](https://www.ebay.co.uk/itm/227423830875)

**Apple MacBook Pro Retina 15in (2014) i7 2.8GHz 16GB 1TB SSD GT 750M — £120.30**
[https://www.ebay.co.uk/itm/800844561513](https://www.ebay.co.uk/itm/800844561513)

**WS11WineCX20.0.4 (Wine engine)**
[https://igiteam.github.io/wine_engines/](https://igiteam.github.io/wine_engines/)

**Official Genuine Sony PS3 PlayStation 3 DualShock 3 Wireless Controller Black — £19.99**
[https://www.ebay.co.uk/itm/840031043465](https://www.ebay.co.uk/itm/840031043465)

**Amazon Basics 4K HDMI Cable 3m — 18Gbps High Speed with Ethernet, 4K@60Hz, 2160p — £8.44**
[https://www.ebay.co.uk/itm/327352257557](https://www.ebay.co.uk/itm/327352257557)

**wiimote_nunchuk_macosx**
[https://github.com/igiteam/wiimote-nunchuk](https://github.com/igiteam/wiimote-nunchuk)

**xbox360_input_gui_py**
[https://github.com/igiteam/xbox360_input_gui_py](https://github.com/igiteam/xbox360_input_gui_py)

**logitec_mx_mouse_3_macos**
[https://github.com/igiteam/logitec_mx_mouse_3_macos](https://github.com/igiteam/logitec_mx_mouse_3_macos)

**igi1-macbook-3d-workstation**
[https://github.com/igiteam/igi1-macbook-3d-workstation](https://github.com/igiteam/igi1-macbook-3d-workstation)

---

