## Table of Contents

* [Getting Started](#getting-started)
   * [Extracting the Fortune Street ISO](#extracting-the-fortune-street-iso)
   * [Important Folders in the Filesystem and What They Do](#important-folders-in-the-filesystem-and-what-they-do)
   * [How to Edit Various Aspects of the Game](#how-to-edit-various-aspects-of-the-game)
   * [Environment, Scene, and Music File Chart](#environment-scene-and-music-file-chart)
* [Language Charts](#language-charts)
   * [Boom Street](#boom-street)
   * [Boom Street: Unsupported Language Behavior](#boom-street-unsupported-language-behavior)
   * [Fortune Street](#fortune-street)
   * [Itadaki Street Wii](#itadaki-street-wii)
* [Next Steps](#next-steps)

## Getting Started
### Extracting the Fortune Street ISO
There are many methods to do this, but if you have never done it before, see our guide [Extracting, Modifying, and Recompressing the Fortune Street ISO](Extracting,-Modifying,-and-Recompressing-the-Fortune-Street-ISO) for a deep dive on the process using [CSMM 0.94](https://github.com/nikkiwritescode/CustomStreetManager/releases).

### Important Folders in the Filesystem and What They Do
|    Folder   | Function                                                                                                         |
|:-----------:|:-----------------------------------------------------------------------------------------------------------------|
| bg          | Holds environments and their data. Fortune Street always uses /langEN but folder use depends on system<br> language in Boom Street. Itadaki Street uses the base folder.|
| chance_card | Holds assets for each of the 128 chance cards.                                                                   |
| chara       | Holds the character model data.                                                                                  |
| common      | Holds the stage curtain effect, loading screen images, and save/load dialogue information.                       |
| game        | Holds board and UI object data as well as minigame data. Uses the same language schema as bg                     |
| effect      | Holds information about the VFX used in the game.                                                                |
| localize    | Holds .csv files containing most in-game text.                                                                   |
| param       | Holds .frb map files.                                                                                            |
| scene       | Holds .scene files, which describe the objects in the .cmpres files in bg and their behavior (such as animation).|
| sound       | Holds the music files as well as Itast.brsar, an Index file of sorts for the music files in the stream subfolder.|

### How to Edit Various Aspects of the Game
Many tools exist that are compatible with the files found in the Fortune Street ISO. This section of the guide will attempt to list some of them.

| Aspect            | How to Edit                        |
|:-----------------:|:-----------------------------------|
| Audio             | [Audacity](https://www.audacityteam.org/download/), [BrawlCrate](https://github.com/soopercool101/BrawlCrate). See our guide [Creating Custom Looping Music with Audacity and BrawlCrate](Creating-Custom-Looping-Music-with-Audacity-and-BrawlCrate) for more on this.|
| Characters        | [BrawlCrate](https://github.com/soopercool101/BrawlCrate) can replace models, textures, and materials found in the .brres files in the `chara` folder. [Blender](https://www.blender.org/download/) and other<br>3D modeling programs can be used to create and export models for this. |
| Dialogue          | [Microsoft Excel](https://www.microsoft.com/en-us/microsoft-365/excel), [LibreOffice Calc](https://www.libreoffice.org/download/download/), [Notepad++](https://notepad-plus-plus.org/downloads/), [Visual Studio Code](https://code.visualstudio.com/), and many other programs can edit CSV files.<br>Even the Notepad built into Windows can open these files.
| Environment       | A combination of tools. [Blender](https://www.blender.org/download/), [Autodesk FBX Converter](https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives), [BrawlCrate](https://github.com/soopercool101/BrawlCrate), [NTCompress](https://github.com/YYoshi241/NEWER-SMBW-LH-Scripts). <br> See our guide [Creating Custom Environments with Blender and BrawlCrate](Creating-Custom-Environments-with-Blender-and-BrawlCrate) for more on this.
| Game Objects | [NTCompress](https://github.com/YYoshi241/NEWER-SMBW-LH-Scripts) can decompress the .cmpres files found in the `game` folder and [its subfolders](#language-charts) and [BrawlCrate](https://github.com/soopercool101/BrawlCrate) can open<br>and edit the resulting .brres files. This includes tile and shop models, warp panels, the casino, etc. |
| Maps              | The [Fortune Avenue](https://github.com/FortuneStreetModding/FortuneAvenue/releases) map editor.     |
| Scene             | Any text editor can the .scene files found in the `scene` folder. I recommend [Notepad++](https://notepad-plus-plus.org/downloads/).
| UI                | A program called [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox) can open the .arc files in the `game` folder and edit the .brlyt UI files within. |

### Environment, Scene, and Music File Chart
In the chart below, the **BG numbers** correspond with the files located in `/files/bg/langEN/` for Fortune Street. For Boom Street, the language code used depends on your Wii's System Language setting, and English uses the `/files/bg/langUK/` folder. Itadaki Street Wii uses the parent folder `/files/bg/` with no language suffix attached.\
The **Scene numbers** correspond with the files located in `/files/scene/`\
The **Music Filename** corresponds with files found in `/files/sound/stream/`

| BG and Scene Number| Associated Map Name| Do Environment Swaps Work?| Associated Music Filename  |
|:------------------:|:------------------:|:-------------------------:|:--------------------------:|
|         001        | Yoshi's Island     |            No             | 20_BGM_MAP_YOSHI.brstm     |
|         002        | Mario Circuit      |            Yes            | 21_BGM_MAP_CIRCUIT.brstm   |
|         003        | Peach's Castle     |            Yes            | 22_BGM_MAP_PEACH.brstm     |
|         004        | Mario Stadium      |            Yes            | 23_BGM_MAP_STADIUM.brstm   |
|         005        | Delfino Plaza      |            Yes            | 24_BGM_MAP_DOLPIC.brstm    |
|         006        | Super Mario Bros.  |            Yes            | 25_BGM_MAP_SMB.brstm       |
|         007        | Bowser's Castle    |            Yes            | 26_BGM_MAP_KOOPA.brstm     |
|         008        | Starship Mario     |            Yes            | 27_BGM_MAP_STARSHIP.brstm  |
|         009        | Good Egg Galaxy    |            Yes            | 28_BGM_MAP_EGG.brstm       |
|         101        | Castle Trodain     |            Yes            | 29_BGM_MAP_TRODAIN.brstm   |
|         102        | Ghost Ship         |            Yes            | 30_BGM_MAP_GHOSTSHIP.brstm |
|         103        | Colossus           |            Yes            | 31_BGM_MAP_MAJINZOU.brstm  |
|         104        | Mt. Magmageddon    |            No             | 32_BGM_MAP_SINOKAZAN.brstm |
|         105        | Slimenia           |            Yes            | 33_BGM_MAP_SLABACCA.brstm  |
|         106        | Robbin Hood Ruins  |            Yes            | 34_BGM_MAP_KANDATA.brstm   |
|         107        | Alefgard           |            Yes            | 35_BGM_MAP_ALEFGARD.brstm  |
|         108        | Alltrades Abbey    |            Yes            | 36_BGM_MAP_DHAMA.brstm     |
|         109        | The Observatory    |            Yes            | 37_BGM_MAP_ANGEL.brstm     |

## Language Charts

These charts are helpful when replacing environments in the `bg` folder, or replacing board objects in the `game` folder. Both folders utilize a similar language structure. For example, if you are using a Boom Street ISO and your System Language is set to Italian, you would need to copy your new environment box to `bg/langIT`, whereas if your language is English and you are using a Fortune Street ISO, you would need to move those same assets to `bg/langEN`. 

The filename of those objects will also need to be altered to match the language folder it is being placed in. The Filename Suffix for each language and game version has been listed in the tables below, along with examples of such filenames.

### Boom Street
| Wii System Language| Which Folder is Used| Filename Suffix | Example Environment Filename | Example Game Object Filename | Notes               |
|:------------------:|:-------------------:|:---------------:|:----------------------------:|:----------------------------:|:--------------------|
|      English       |       langUK        |       _UK       |       bg003_UK.cmpres        |      game_board_UK.arc       |                     |
|      French        |       langFR        |       _FR       |       bg003_FR.cmpres        |      game_board_FR.arc       |                     |
|      German        |       langDE        |       _DE       |       bg003_DE.cmpres        |      game_board_DE.arc       |                     |
|      Italian       |       langIT        |       _IT       |       bg003_IT.cmpres        |      game_board_IT.arc       |                     |
|      Spanish       |       langES        |       _ES       |       bg003_ES.cmpres        |      game_board_ES.arc       |                     |

### Boom Street: Unsupported Language Behavior
| Wii System Language| Which Folder is Used| Filename Suffix | Example Environment Filename | Example Game Object Filename | Notes               |
|:------------------:|:-------------------:|:---------------:|:----------------------------:|:----------------------------:|:--------------------|
|       Dutch        |       langUK        |       _UK       |       bg003_UK.cmpres        |      game_board_UK.arc       |                     |
| Simplified Chinese |       langUK        |       _UK       |       bg003_UK.cmpres        |      game_board_UK.arc       |                     |
|Traditional Chinese |       langUK        |       _UK       |       bg003_UK.cmpres        |      game_board_UK.arc       |                     |

### Fortune Street
| Wii System Language| Which Folder is Used| Filename Suffix | Example Environment Filename | Example Game Object Filename | Notes               |
|:------------------:|:-------------------:|:---------------:|:----------------------------:|:----------------------------:|:--------------------|
|        ANY         |       langEN        |       _EN       |       bg003_EN.cmpres        |      game_board_EN.arc       |                     |

### Itadaki Street Wii
| Wii System Language| Which Folder is Used| Filename Suffix | Example Environment Filename | Example Game Object Filename | Notes       |
|:------------------:|:-------------------:|:---------------:|:----------------------------:|:----------------------------:|:------------|
|        ANY*        |     root folder     |       None      |        bg003.cmpres          |        game_board.arc        | *Unverified |

## Next Steps
If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.

**Nikkums' House** *(where the most active FS modding-related discussion
is taking place)*:\
<https://discord.gg/DE9Hn7T>

**For the latest Fortune Street modding tools:**\
<https://github.com/FortuneStreetModding>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>
