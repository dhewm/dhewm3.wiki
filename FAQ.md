### How can I configure ...

Try the **dhewm3 Settings menu**, it allows configuring a lot of things missing in the regular main menu.  
It can usually be opened with `F10`, if that fails open the console (`Shift+Esc`) and enter `dhewm3Settings`.

### Which game data files are required?

Data files for the original _Doom 3_, including the MD5 hash:
<pre>
MD5 (base/pak000.pk4) = 71b8d37b2444d3d86a36fd61783844fe
MD5 (base/pak001.pk4) = 4bc4f3ba04ec2b4f4837be40e840a3c1
MD5 (base/pak002.pk4) = fa84069e9642ad9aa4b49624150cc345
MD5 (base/pak003.pk4) = f22d8464997924e4913e467e7d62d5fe
MD5 (base/pak004.pk4) = 38561a3c73f93f2e6fd31abf1d4e9102
MD5 (base/pak005.pk4) = 2afd4ece27d36393b7538d55a345b90d
MD5 (base/pak006.pk4) = a6e7003fa9dcc75073dc02b56399b370
MD5 (base/pak007.pk4) = 6319f086f930ec1618ab09b4c20c268c
MD5 (base/pak008.pk4) = 28750b7841de9453eb335bad6841a2a5
</pre>

And if you own the expansion pack _Resurrection of Evil_:
<pre>
MD5 (d3xp/pak000.pk4) = a883fef0fd10aadeb73d34c462ff865d
MD5 (d3xp/pak001.pk4) = 06fc9be965e345587064056bf22236d2
</pre>

Note that you have to patch your game to version v1.3.1 to obtain all files.

If you bought the game on CDs/DVD, base/pak000.pk4 - pak004.pk4 and d3xp/pak000.pk4 can be found
on the disks, the other files are from the patch. If you bought it on Steam it should already be fully patched.

On Linux (and probably other Unix-like systems and maybe even Windows with a mingw shell) you can
extract the needed files from [the official 1.3.1 patch for Linux](http://files.holarse-linuxgaming.de/native/Spiele/Doom%203/doom3-linux-1.3.1.1304.x86.run) with:
```
sh /path/to/doom3-linux-1.3.1.1304.x86.run --tar xvf --wildcards base/pak* d3xp/pak*
```

#### How do I get the files using Steam?

First you need to buy the game (and the Resurrection of Evil Addon, if you want that too), of course.

On **Windows**, *just install* it and copy the game data from there (see above for what files are needed).

On **Linux**, the process is the same, but since the game is Windows-only on Steam, you may need to change a setting before Steam will let you install it. Open the Steam settings, go to the "Steam Play" section, and make sure "Enable Steam Play for all titles" is checked. Then, simply proceed as you would on Windows. (Note that changing this setting will enable all Windows titles to be downloaded, not just Doom 3, so you might want to disable it after it's finished downloading to avoid confusion.)

On **macOS**, Steam Play is not available, so unfortunately you can't just install the game.
However, you can still download the game with **[SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)**.  
[this description](https://developer.valvesoftware.com/wiki/SteamCMD#OS_X) on how to install SteamCMD on your system. You won't have to create a new user.

Then you can download doom3 with  
```
./steamcmd.sh +@sSteamCmdForcePlatformType windows +login <YOUR_STEAM_LOGIN_NAME> +force_install_dir ./doom3/ +app_update 9050 validate +quit
```  
(replace `<YOUR_STEAM_LOGIN_NAME>` with your steam login name)  
When it's done you should have the normal windows installation of doom3 in `./doom3/` and the needed files in `./doom3/base/`  
It should be possible to get the *Resurection of Evil* data in the same way, by replacing `9050` with `9070`.  
That number is the "AppID" of Doom3/RoE; if you wanna use this to get the data of other games you own, you can look up the AppID at https://steamdb.info/

#### Can I use the _Doom 3 BFG_ data files with _dhewm 3_?

No. Doom 3 BFG uses different formats for the archives and the game data itself.  
Try _[RBDoom3BFG](https://github.com/RobertBeckebans/RBDOOM-3-BFG/)_.

### Where do I need to put the game data files?

Each mod keeps its data files in its own sub directory relative to the so called `BASEPATH`. For the original game the sub directory is named `base` and the expansion is named `d3xp`.

_dhewm 3_ tries to find the `BASEPATH` in the following order:

For _Windows_:
* Next to the binary `dhewm3.exe`
* The original _Doom 3_ installation directory (if you have installed the game from CD)
* The steam _Doom 3_ installation directory

For _*nix_:
* The data directory which was configured at compile time (`$CMAKE_INSTALL_PREFIX/share/dhewm3`; the default is `/usr/local/share/dhewm3`)
* Next to the binary `dhewm3`
* The default _Doom 3_ installation directory `/usr/local/games/doom3` (if you have installed the game from CD)

For _OSX_:
* The directory the bundle is in

You can also tell dhewm3 which folder to use as basepath with the `fs_basepath` commandline option, like  
`./dhewm3 +set fs_basepath /home/HansWerner/Games/doom3`

Data files can also be placed in the savegame folder (see below). These will always take precedence over the paths listed above on all platforms.

### Where do I find the config files and savegames and dhewm3log.txt?

For _Windows_:
* `My Games\dhewm3` in your localized `My Documents`

For _*nix_:
* config files: `$XDG_CONFIG_HOME/dhewm3` (default: `$HOME/.config/dhewm3`)
* savegames and **dhewm3log.txt**: `$XDG_DATA_HOME/dhewm3` (default: `$HOME/.local/share/dhewm3`)

For _OSX_:
* `Library/Application Support/dhewm3` in your home directory

#### Can I use my existing savegames from original Doom3?

This isn't tested much, but [seems to work](https://github.com/dhewm/dhewm3/issues/216).
Just copy them to the right folders (see question right above this one).
* On Linux you can find the old Savegames in `$HOME/.doom3/base/savegames/` (or `d3xp` or some mod name instead of `base`), so copy the savegame folder to `$XDG_DATA_HOME/dhewm3/base/`
* On Windows the savegames are in the installation directory (for example `Doom 3\base\savegames\`). Move the `savegames` folder to `My Documents\My Games\dhewm3\base\`.

### The console key does not open the console. How to fix?
This is a side effect of the move to SDL.

You can just open it by pressing `Shift` and `Escape` at the same time.

Or you start the game once with the command line parameter: `+set in_kbd german`
and open it with the key below Escape (`^` on German layout, `~` on US layout, etc)

Current supported layouts are: `english` `french` `german` `italian` `spanish` `turkish`

If your layout is not supported, file a bug. You need to mention the symbol codes of the console key for your keyboard layout. These can be taken from [this codepage](http://en.wikipedia.org/wiki/ISO/IEC_8859-1#Codepage_layout). We need the codes (the bold ones) for the symbol you get when pressing that key, once without and once with shift.

### How do I enable the OpenAL EFX sound effects?
Just enable `EAX 4.0 HD` in the system options.

### Is the Demo Version of Doom3 supported?

Yes, but only in [dhewm3 1.5.1pre1 and newer](https://github.com/dhewm/dhewm3/releases/).

### Does it work on Raspberry Pi?

Not really.  
It doesn't seem to work at all on **Raspberry Pi 3 and older** (you might get it to display the main menu but it will crash once you try to start the actual game).  
It *does* work on **Raspberry Pi 4** (at least the 4GB version, I haven't tested others) but the performance is really poor.

### Performance on my laptop is bad!

If it has two GPUs, iGPU that's part of the CPU and a dedicated GPU, make sure the dedicated GPU is used for dhewm3.  
How that's done exactly depends on your operating system and GPU vendor.  
On Windows it might also help to tell Windows to run it in "High Performance" mode, see https://github.com/dhewm/dhewm3/issues/559#issuecomment-1960955134

On startup dhewm3 logs the used *OpenGL renderer*, which usually names active GPU.  
From dhewm3 1.5.5 on, the *dhewm3 Settings Menu* (usually opened with F10 or by entering `dhewm3Settings` in the console) also shows this OpenGL information at the bottom of its *Video Options* tab.

Apart from the GPU issue, things tend to run smoother on laptops when their power supply is plugged in, because then they often disable some energy saving features that are active when running from battery.

### What's with the name

dhewm3 was started by the amazing [dhewg](https://github.com/dhewg), who did all of the hard work of porting Doom3 to SDL, OpenAL and to be 64bit-compatible.  
So "dhewm3" is a contraction of "dhewg's Doom3".

### Why are there no official 64bit builds for Windows?

The official releases for Windows are 32bit for several reasons:
* Doom3 has hand-optimized assembly code for 32bit x86 on Windows, so 32bit Windows builds might run faster than 64bit builds
* I only want one kind of binaries for official Windows build, as long as that's feasible (and it is, those 32bit binaries run just fine on Win64)
  - That's less work for me - the release binaries are built and tested manually
  - This reduces possible confusion for mod DLLs (mixing 64bit dhewm3.exe and 32bit sikkmod.dll or whatever - or vice versa - doesn't work)
  - Yes, nowadays 32bit Windows isn't that relevant anymore (not sure if even still officially supported?), but when dhewm3 started it very much was, so shipping only 64bit binaries would've been a bad idea

