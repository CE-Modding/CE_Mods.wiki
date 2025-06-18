# Arma 3 Settings
## System Requirements (Version 2.20)
![System Requirements](https://i.gyazo.com/a72c16e753342fa1abc17a736236d050.png)

# Arma 3 Sync Settings

## Launcher Options
![Launcher Options](https://i.gyazo.com/1a816e242855667416dbc892665f4059.png)

### Use Image Above For Reference ONLY (As Its Set To My PC Specs), See Below For How To Set Them To Your Specs <br>

#### Performance (Check Boxes / Selections)

**Max Memory**
- This checkbox is useless, as it only allows you to set a maxiumum memory of 4gb aka DO NOT USE THIS

**CPU Count**
- Only use this if you want to intentionally limit how many CPU cores the game can use. 
    - The engine can already automatically detect how many cores you have, so you do not need to tell it that.
- IF you are using an external tool to adjust the "Process Affinity", which REDUCES the number of CPU cores the game can access, you need to use -cpuCount to inform the game about how many cores it can actually use.
    - If the amount of reduced cores available is not an option in the dropdown, you need to input this via the **Additional Parameters** text box, writing "-cpuCount=X" with XX being the cores,

**ExThreads**
- The -exThreads parameter should not be used. 
    - If you have a 4 core CPU or better, all of them are already enabled by default; if you have fewer than 4 cores, enabling more exThreads is more likely to cause harm than to be helpful.

**Malloc: Memory Allocator**
- Highly Advised To Use GoldJohnKings' MiMalloc https://github.com/GoldJohnKing/mimalloc/releases 
    - Download the latest release (not pre-release!) & Move The File To Your ROOT Arma 3 Folder (Then DLL folder)
        - To Find This Go To Steam Library, Right Click Arma 3,  Manage, Browse Local Files (Select This!).
        - Inside The Arma 3 ROOT Folder, Find & Open The DLL folder, Paste The MiMalloc Downloaded File Into Here.
    - Refresh Arma 3 Sync (Close & Reopen It)
    - Should Now Be Able To Select The Downloaded DLL In The List.

**Enable HT: Hyper Threading**
- The -enableHT parameter has no effect if -cpuCount is set, so setting both is wrong. 
    - Bohemia's tests have shown that -enableHT performs worse, but it may depend on your hardware.

**Huge Pages: https://en.wikipedia.org/wiki/Page_(computer_memory)#Huge_pages**
- Allows Malloc to use HUGE Virtual Memory Page Files

**No Splash Screen: Tells The Engine To Bypass The Splash Screens**
- Skips The Logos When Launching The Game.

**Default World Empty: The Arma 3 Main Menu, Will Load A Blank / Empty Background**
- Stops The Main Menu's Background Video & Sound

**No Logs: NEVER TICK THIS, IT STOPS RPT (Error / Crash Files) BEING CREATED!**

#### Additional Parameters
The Following, Are Things That You Need To Input (Write)...
- Calculating Binary Values: https://www.gbmb.org/gb-to-mb

**-MaxMem=**
- You Need To Set This To Your MAX Memory, Minus 4GB, Ensure It Is In Binary (Use [GBMB](https://www.gbmb.org/gb-to-mb))! 
- This Is A LIMIT Amount, Not A Target Amount.  
Result: This Result Is For a PC with 32GB  RAM.
```
-MaxMem=28672
```

**-MaxVRAM=**
- You Need To Set This To Your MAX VRAM (GPU Video RAM), Ensure It Is In Binary (Use [GBMB](https://www.gbmb.org/gb-to-mb))!
- This Is A LIMIT Amount, Not A Target Amount.  
Result: This Result Is For a PC with 12GB VRAM.
```
-MaxVRAM=12288
```

#### Arma 3 Executable Location
**ALWAYS ENSURE YOU ARE USING a x64.exe!**
- Arma3_x64.exe is the default
- Arma3profiling_x64.exe Is A Special Performance + Profiling Build
    - From 3CB's LifeTap, Here Is A Full Explanation:
        ![PerformanceProfilingExplanation](https://i.gyazo.com/55a84b05b1645748314eb90dcbeff439.png)

- Why not 32 bit? Bohemia's 2.20 OPREP explains:
    - Update 2.20 will be the last version of Arma 3 supporting its 32-bit application to a reasonable degree. 
    - We will no longer maintain both builds, and will focus any future efforts purely on 64-bit. 
    - The vast majority of Steam users and Arma 3 players have long since switched over, and we hope everyone else will too, especially those who may be unintentionally using the 32-bit version. 
    - We will keep a frozen 2.20 legacy branch available on Steam for those who really need it, but it will unfortunately not be possible for it to be forward-compatible (no multiplayer with newer versions). 
    - Our motivation for doing this is simply that it has been increasingly restrictive to maintain 32-bit compatibility. 
    - It has restricted the usage of newer C++ language features, certain optimizations, etc. 
    - Deprecating support will save our very small remaining Live Ops team valuable time, and it will unlock some more optimization opportunities. 
    - In a similar vein, we will also drop support for Windows 7 and 8, just like Steam has already done for its client.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
















## Video Settings
### Auto-Detect
- Always, Always, Always Use Auto-Detect BEFORE Setting / Editing Your Video Settings.
- 
