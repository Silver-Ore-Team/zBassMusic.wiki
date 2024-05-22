## How to use zBassMusic

zBassMusic is a native plugin for Gothic based on [union-api](https://gitlab.com/union-framework/union-api/) for Gothic modders who would like to use a better music system for their soundtracks. If you are a Gothic player, the plugin is completely useless for you, because it wouldn't provide any benefits on base game and mods using original system.

## Download

You can download the release builds from [GitHub Releases](https://github.com/Silver-Ore-Team/zBassMusic/releases). The available options are:
* **zBassMusic-vX.Y.Z.vdf** - plugin packed in a Gothic VDF volume, needs some loader (like Union) to be included in a game
* **zBassMusic-vX.Y.Z.zip** - archive with the plugin DLL and its dependencies, can be loaded as a standalone plugin or included with Union
* **zBassMusic-vX.Y.Z-pdb.vdf/zBassMusic-vX.Y.Z-pdb.zip** - same as above but compiled with the Debug Symbols, useful for development if you use a debugger

In most cases, you should use the newest Release version and upgrade it on regular basis. Every build is multiplatform and works on Gothic I, Gothic Sequel, Gothic II Classic and Gothic II Night of the Raven engines. Nightly and development builds can be downloaded from [GitHub Actions](https://github.com/Silver-Ore-Team/zBassMusic/actions) if you'd like to live on an edge.

## Install

There are several ways of including zBassMusic in a mod, depending on your preferences.

### Using Union 1.0m

The easiest solution is to use Union 1.0m runtime. In this case, you and your players have to install [Union from this link](https://worldofplayers.ru/threads/40376/) on their Gothic installation in order to load the plugin.

#### Option 1: Autorun
Download ZIP release and place the files in:
* **bass.dll** in `<GOTHIC_DIR>/System`
* **zBassMusic.dll** in `<GOTHIC_DIR>/System/Autorun`
* **UnionAPI.dll** in `<GOTHIC_DIR>/System/Autorun`

The Autorun method loads the plugin every time when you run the game and doesn't care if it's a mod or not. This method is useful only for development, but you shouldn't ship your mod like that, because it may interfere with other mods.

#### Option 2: DLL in SystemPack.ini
Download ZIP release and place all DLL files in `<GOTHIC_DIR>/System`. Then in SystemPack.ini you can specify a list of plugins to load:
```
[PLUGINS]
UseAdaptiveHooks = false
PluginList = *UnionAPI, zBassMusic   ; <-- here. UnionAPI has a * symbol to make sure it loads first.
UseVDFS = true
AutorunFilter = dll, m3d, src, d
AutorunDependenciesSortion = true
IgnoreList = 
ShowAdaptiveReport = false
UnIgnoreList = 
```

#### Option 3: VDF in Data
Download VDF release and place the file in `<GOTHIC_DIR>/Data`. It works similar to Autorun method because the plugin will load with every game.

#### Option 4: MOD in Data/ModVDF (BEST FOR DISTRIBUTION)
The best way of including zBassMusic is your mod is to actually include it as one of the .mod files. Download VDF release and change the file extension to .mod (.mod files are just .vdf). Place your mod and zBassMusic.mod in `<GOTHIC_DIR>/Data/ModVDF`. Then you can include the plugin in your .ini file:
```
[FILES]
VDF=MySuperDuperMod_Powrotnik_3_0.mod  zBassMuisc.mod   
; NOTICE DOUBLE SPACE! You have to separate every .mod file with 2 spaces.
```

zBassMusic will load only when you start the mod using GothicStarter, so it's perfect for distribution.

#### Option 5: Embed DLLs in your MOD
You can also download ZIP release and insert the files directly to your .mod file. In this case, every file should go to `System/Autorun/` directory inside VDF.

#### DLL couldn't load if using VDF/MOD

zBassMusic uses `bass.dll` library which is not related to Gothic and Union, so sometimes it may not work from VDF/MOD. In this case, just copy `bass.dll` to `<GOTHIC_DIR>/System`. 


### Standalone using SystemPack

zBassMusic can run on a clean Gothic version with only System Pack. To load it, download ZIP release and place all the files in `<GOTHIC_DIR>/System`. Then create a new file `<GOTHIC_DIR>/System/pre.load` with following contents:
```
zBassMusic.dll
```


### Using union-universal-loader

zBassMusic is not compatible with union-universal-loader at this moment. If you prefer this method, just include it in `pre.load` as a standalone plugin. 


### Using custom DLL loader (eg. Ikarus)

You can load the plugin DLL into Gothic memory using any DLL loader. If you are using Ikarus, it has a `LoadLibrary` function exactly for that. For example, you can load zBassMusic in the Startup Init:
```
func void INIT_GLOBAL()
{
    LoadLibrary("UnionAPI.dll");
    LoadLibrary("zBassMusic.dll");
    // ...
}
```




