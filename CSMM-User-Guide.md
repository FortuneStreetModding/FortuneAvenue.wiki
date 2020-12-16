First of all, you need to open the Custom Street Map Manager under Tools -> Open CSMM.
![CSMM_Open.png](https://user-images.githubusercontent.com/4169014/95120181-71ea7880-074d-11eb-95ed-79b688b024fe.png)

# CSMM Main UI

When CSMM starts up, it is best to first open your Boom Street wbfs or iso file by clicking on "Set Input WBFS/ISO".

![CSMM_Main.png](https://user-images.githubusercontent.com/4169014/95120107-51bab980-074d-11eb-823f-2579e799ce70.png)

In the center you see the table of all standard maps of Boom Street. The first 18 maps are for the standard rules the latter 18 for the basic rules. The unused maps are not shown here unless you click on the checkbox "Show Unused" at the bottom of the ui.

Editting the values in the UI is not possible. If you want to modify a map you need to export the corresponding md file first (md = map descriptor). Then you edit the exported md file and import it back using Import md. 

# Map Descriptor

The map descriptor md file defines the data that is to be written into the WBFS/ISO file. It is also a markdown file at the same time and as such can easily be viewed within github. Check the map templates to see how such a markdown file is structured:
- [Template Map Good Egg Galaxy](https://github.com/FortuneStreetModding/CommunityMaps/tree/master/TemplateMap_Colony)
- [Template Map Colossus](https://github.com/FortuneStreetModding/CommunityMaps/tree/master/TemplateMap_Colossus)

The structure is as follows:
- The first heading is always the English name of the map. The section contents is the English description of the map.
- For the next headings the parser checks for certain keywords:
- If the heading contains the keywords Properties, Configuration or Localization then the table contained in that section is parsed as a key value map
- If the heading contains the keywords Background, Background Music or Venture Card then the table contained in that section is parsed as true/false list with the the string :o: denoting a true entry.

## Map Configuration

In this section of the map descriptor file the following properties need to be specified:

| Property | Description |
| ----- | --------- |
| Rules | This determines the rules under which this map will be played. It can either be `Standard` or `Easy`. |
| Theme | Which theme to use for this map. It can be either `Mario` or `Dragon Quest`. This affects visuals and music but has no effect on the actual game play. |

# FAQ

### Which fortune street files does CSMM modify?

| File <img width=400/> | Description |
| ---- | ----------- |
| /sys/main.dol | CSMM modifies around 10k bytes of data in the main.dol file. It relocates the map data tables, installs various ASM hacks (e.g. the Event Square, some bug fixes in the game, etc) and of course writes the data of the stages themselves. |
| /files/param/XXX.frb | CSMM will add (and replace existing) .frb files in this directory. |
| /files/localize/ui_message.&ast;.csv | The vanilla main.dol reuses the same description and names of the maps for both their easy and standard variants. CSMM allocates new messages so that it is possible to have different map names and descriptions in easy and standard mode. It will only modify the map name and description messages and leave the rest of the .csv file unmodified. That way, custom message edits will be preserved. |
| /files/game/lang&ast;/game_sequence_&ast;.arc/timg/ui_menu007_XXX.tpl <br> /files/game/lang&ast;/game_sequence_wifi_&ast;.arc/timg/ui_menu007_XXX.tpl <br> /files/game/game_sequence.arc/timg/ui_menu007_XXX.tpl <br> /files/game/game_sequence_wifi.arc/timg/ui_menu007_XXX.tpl | If there are any new map icons to be inserted into the game, CSMM will convert the map icons from png to tpl and add (and replace existing) ones in this location. Note that the game_sequence files are archives, as such CSMM first needs to extract them and then to repack them again. This process takes up more time to patch. |
| /files/game/lang&ast;/game_sequence_&ast;.arc<br\>/files/game/lang&ast;/game_sequence_wifi_&ast;.arc<br\>/files/game/game_sequence.arc<br\>/files/game/game_sequence_wifi.arc | If there are any new map icons to be inserted into the game, CSMM will inject them in these files.  |

### What is affected by which theme is choosen?

| Mario | Dragon Quest |
| ----- | --------- |
| Warp Pipes | Warp Swirls |
| Doors | Warp Swirls |

# Cache

When opening an input WBFS/ISO file, CSMM will extract its contents and you can see a new folder residing in the same directory as Fortune Avenue. The name of the folder will be the same as the WBFS/ISO you selected. This cache will be kept and reused by CSMM for the case that the same WBFS/ISO will be patched again. 