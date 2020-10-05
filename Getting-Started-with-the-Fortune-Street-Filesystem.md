### Table of Contents

* [Getting Started](#getting-started)
   * [Extracting the Fortune Street ISO](#extracting-the-fortune-street-iso)
   * [Important Folders in the Filesystem and What They Do](#important-folders-in-the-filesystem-and-what-they-do)
   * [How to Edit Various Aspects of the Game](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/_new#how-to-edit-various-aspects-of-the-game)
* [Next Steps](#next-steps)

Getting Started
===============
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
| Character Models  | [BrawlCrate](https://github.com/soopercool101/BrawlCrate) can export the model to .dae, which can be imported to [Blender](https://www.blender.org/download/) and other 3D modeling programs.
| Dialogue          | [Microsoft Excel](https://www.microsoft.com/en-us/microsoft-365/excel), [LibreOffice Calc](https://www.libreoffice.org/download/download/), [Notepad++](https://notepad-plus-plus.org/downloads/), [Visual Studio Code](https://code.visualstudio.com/), and many other programs can edit CSV files. Even the Notepad built into Windows can open these files.
| Environment       | A combination of tools. [Blender](https://www.blender.org/download/), [Autodesk FBX Converter](https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives), [BrawlCrate](https://github.com/soopercool101/BrawlCrate), [NTCompress](https://github.com/YYoshi241/NEWER-SMBW-LH-Scripts). <br> See our guide [Creating Custom Environments with Blender and BrawlCrate](Creating-Custom-Environments-with-Blender-and-BrawlCrate) for more on this.
| Maps              | The [Fortune Avenue](https://github.com/FortuneStreetModding/FortuneAvenue/releases) map editor.     |
| Scene             | Any text editor can .scene files. I recommend [Notepad++](https://notepad-plus-plus.org/downloads/).
| UI                | A program called [Switch Toolbox](https://github.com/KillzXGaming/Switch-Toolbox) can open the .arc files in the game folder and edit the .brlyt UI files within. |

Next Steps
==========

If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.

**Nikkums' House** *(where the most active FS modding-related discussion
is taking place)*:\
<https://discord.gg/DE9Hn7T>

**For the latest Fortune Street modding tools:**\
<https://github.com/FortuneStreetModding>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>
