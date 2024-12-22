# Arma 3 Settings

## Video Settings
### Auto-Detect
- Always, Always, Always Use Auto-Detect BEFORE Setting / Editing Your Video Settings.
- 


# Arma 3 Sync Settings

## Launcher Options
![Launcher Options](https://i.gyazo.com/1a816e242855667416dbc892665f4059.png)

### Use Image Above For Reference ONLY (As Its Set To My PC Specs), See Below For How To Set Them To Your Specs <br>

#### Performance (Check Boxes / Selections)

**Malloc: Memory Allocator** <br>
- Highly Advised To Use GoldJohnKings' MiMalloc https://github.com/GoldJohnKing/mimalloc/releases
    - Download & Move The File To Your ROOT Arma 3 Folder (Then DLL folder)
        - To Find This Go To Steam Library, Right Click Arma 3,  Manage, Browse Local Files (Select This!).
        - Inside The Arma 3 ROOT Folder, Find & Open The DLL folder, Paste The MiMalloc Downloaded File Into Here.
    - Refresh Arma 3 Sync (Close & Reopen It)
    - Should Now Be Able To Select The Downloaded DLL In The List. 

**Enable HT: Hyper Threading**
- IF THIS OPTION IS NOT GREYED OUT, ALWAYS SELECT IT.

**Huge Pages: https://en.wikipedia.org/wiki/Page_(computer_memory)#Huge_pages**
- Allows Malloc to use Huge Virtual Memory Page Files

**No Splash Screen: Tells The Engine To Bypass The Splash Screens**
- Skips The Logos When Launching The Game.


**Default World Empty: The Arma 3 Main Menu, Will Load A Blank / Empty Background**
- Stops The Background Video Including Sound

**No Logs: NEVER TICK THIS, IT STOPS RPT (Error / Crash Files) BEING CREATED!**

#### Additional Parameters
The Following, Are Things That You Need To Input (Write)...
- Calculating Binary Values: https://www.gbmb.org/gb-to-mb
**-MaxMem=**
- You Need To Set This To Your MAX Memory, Minus 4GB, Ensure It Is In Binary (Use [GBMB](https://www.gbmb.org/gb-to-mb))! 
- This Is A LIMIT Amount, Not A Target Amount.  
Result: This Result Is For My Personal Computer, I Have 32GB RAM.
```
-MaxMem=28672
```

**-MaxVRAM=**
- You Need To Set This To Your MAX VRAM (GPU Video RAM), Ensure It Is In Binary (Use [GBMB](https://www.gbmb.org/gb-to-mb))!
- This Is A LIMIT Amount, Not A Target Amount.  
Result: This Result Is For My Personal Computer, I Have 12GB VRAM.
```
-MaxVRAM=12288
```

#### Arma 3 Executable Location
**ALWAYS ENSURE YOU ARE USING a x64.exe!**
- Arma3_x64.exe is the default
- Arma3profiling_x64.exe Is A Special Performance + Profiling Build
    - From 3CB's LifeTap, Here Is A Full Explanation:
        ![PerformanceProfilingExplanation](https://i.gyazo.com/55a84b05b1645748314eb90dcbeff439.png)