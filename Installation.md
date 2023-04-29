***Don't use custom wrapper on official servers (like battle.net) you will be likely banned.***

---

Download desired version from [Releases](https://github.com/bayaraa/d2gl/releases) and extract into Diablo 2's installation folder.  
Disable all compatibility mode if you enabled on Game.exe and Diablo II.exe.  

Run Game.exe without any flag will open game in DDraw mode (except 1.14d).  
Run Game.exe with `-3dfx` flag will open game in Glide mode (don't use ``-w`` flag).  
`Ctrl+O` (O as a letter) brings option menu and almost every setting can be changed directly in-game.  
See setting detail [Configuration](https://github.com/bayaraa/d2gl/wiki/Configuration).

## Widescreen

If you want to play in widescreen D2GL compatible with [SGD2FreeRes](https://github.com/mir-diablo-ii-tools/SlashGaming-Diablo-II-Free-Resolution).  
Open `d2gl.ini` file and set `load_dlls_late` like below.
```ini
load_dlls_late=SGD2FreeRes.dll
```
If `d2gl.ini` is not exist run game once it will create one.