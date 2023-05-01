***Don't use custom wrapper on official servers (like battle.net) you will be likely banned.***

---

Download desired version from [Releases](https://github.com/bayaraa/d2gl/releases) and extract into Diablo 2's installation folder.  
D2 `1.14d` dropped software rendering. So don't put ddraw.dll into game folder.  
Disable all compatibility mode if you enabled on Game.exe and Diablo II.exe.  

Run Game.exe without any flag will open game in DDraw mode (except 1.14d).  
Run Game.exe with `-3dfx` flag will open game in Glide mode (don't use ``-w`` flag).  
`Ctrl+O` (O as a letter) brings option menu and almost every setting can be changed directly in-game.  
See setting detail [Configuration](https://github.com/bayaraa/d2gl/wiki/Configuration).  
&nbsp;

## Widescreen

D2GL compatible with [SGD2FreeRes](https://github.com/mir-diablo-ii-tools/SlashGaming-Diablo-II-Free-Resolution). If you want to play in widescreen download [SGD2FreeRes](https://github.com/mir-diablo-ii-tools/SlashGaming-Diablo-II-Free-Resolution) and extract into game folder.  
Open `d2gl.ini` file and set `load_dlls_late` like below.
```ini
load_dlls_late=SGD2FreeRes.dll
```
If `d2gl.ini` is not exist run game once it will create one.  
&nbsp;

Add desired resolution to `SGD2FreeResolution.json`.  
If `SGD2FreeResolution.json` is not exist run game once it will create one.  
&nbsp;

## Command Line Parameters

- `-3dfx` : game will run on glide wrapper (glide3x.dll).
- `-log` : game will create `d2gl.log` file (general D2GL log, *might have performance impact*).
- `-config [file name]` : D2GL will use or create `d2gl_[file name].ini` (useful if you run multiple instance with same game.exe).