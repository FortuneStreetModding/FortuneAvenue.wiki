# Fortune Street main.dol Editing Guide
## By MysticMismagius
With codes from Deflaktor, Nikkums, and Noah Schroeder

***

## Table of Contents

[The Basics](#the-basics)

[Extraction and Injection](#extraction-and-injection)

[Editing the main.dol file](#editing-the-maindol-file)

[Hexadecimal Numbers Are Weird]

[CSMM’s Effects on the Main.dol file]

[File Hygiene and Version Differences]

[External Links]

## The Basics

**What is the main.dol? Why might one want to edit it?**

The main.dol is the main executable file in Wii and Gamecube games. Every game has this file in it, and in most games it contains game logic and variables. If you need a short overview of the kinds of things that can be reprogrammed with the main.dol, review the table of contents. One can substantially change the way the game plays by editing the main.dol, so being able to edit it effectively is a valuable tool for any modder. 

**What external programs do I need to edit the main.dol?**

You will need two external programs. The first is a program that extracts files from your .iso file and reinserts them when you’re done. The second is a hex editor: a program that allows you to directly edit the bytes of any file. For this guide, I use WiiScrubber as the ISO filesystem manager, and HxD as the hex editor. You can use whatever works for you.

**Is there a key to the tables in this guide?**

This is the format for displaying edits for this guide. 

![Or shoutouts to Simpleflips, if you're so inclined.](https://cdn.discordapp.com/attachments/520332611223158785/830678726399492116/Screen_Shot_2021-04-11_at_1.37.32_AM.png)

**Name of Edit:** The edit’s title, or an abridged description of what it does.

**Offset:** The offset of the main.dol in which the relevant bytes are located. Read below for a more detailed explanation on offsets.

**Original Bytes:** The bytes to be edited, as they exist on the vanilla game’s main.dol.

**Patched Bytes:** The bytes after editing. Many of these edits contain at least one variable, as shown by either a set of question marks (??), or a letter higher than F (XX). This means that the edit is customizable to your tastes. It will function slightly differently depending on what you set the variable to, but as long as the non-variable parts of the edit are the same, the code should work.

**Author:** The person who made/discovered the edit. Many of these edits were not discovered by me, and I could not have made this guide without the help of the talented modders who discovered them!

***

## Extraction and Injection

When you load the .iso file into your file system manager, you will see a menu containing the partitions of the game disc. Fortune Street is not split up into partitions, so you will only see “Partition 0”.
 
<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830684339142131742/1._WiiScrubber_1.png" width="675">

Click the [+] symbol to open it. This will display all the files in the Fortune Street ROM filesystem. The fifth file in the partition is the main.dol file. Right click on it, then click “Extract”. 

<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830684841816096792/2._WiiScrubber_2.png" width="675">

This will open a prompt for you to save the file. This does not need to be named “main.dol”. But it does need to have “.dol” as its file extension, otherwise the file will not be usable. Once you click “Save”, you can access the main.dol file from the location you saved it to.

Once the main.dol file has been edited to your satisfaction, reopen WiiScrubber and load your .iso like before. Follow the previous steps to reach the main.dol in the .iso and right click it. But this time, instead of clicking “Extract” in the right click menu, click “Replace”. 

<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830685321963896852/4._WiiScrubber_3.png" width="675">

This will open a prompt to inject a new file into the ROM. Find the location where your edited main.dol file is located, click on it, and then click “Open”. If you’ve followed these steps correctly, you should see a message that reads: “Successfully replaced. Now reparsing”. 

<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830688841077751828/Screen_Shot_2021-01-22_at_11.31.36_AM.png" width="675">
<p align="center"><sub><i>This may be different if you are using a filesystem manager that isn't WiiScrubber.</i></sub>
</p>

If you see this message, congratulations! You’re almost done. Click “OK”, wait 3-5 seconds, and then exit WiiScrubber. Your edited main.dol should now be in your ROM. Open the ROM's .iso in Dolphin and test out the changes you’ve made. If they all work the way you expected them to, then you’re done! 

## Editing the main.dol file

When you open the main.dol file in your hex editor, you will see something like this:

<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830690032389980160/3._Hex_Editor_Overview.png" width="500">

The black and gray hexadecimal numbers in the middle of this window represent data within the main.dol file. When editing the file, these are the numbers that get changed. Each two-digit number is one byte of data. When you alter one digit of a byte, you are altering the entire byte.

The blue hexadecimal numbers on the top and left sides of the window represent the “offset” of each byte of data. The columns represent the final digit of the offset, while the rows represent every other digit. For example, the highlighted section in the image above begins with offset 000F5F38. The section is on row 000F5F3X, and the first byte is on column 8 of that row. The offset is similar to coordinates on a map: it describes which byte of data is being referred to, and where it is on the file. In HxD you can press Control+G to go to any offset you enter into a text prompt. 

The black text on the right side of the window is the hex digits in the middle, translated to plaintext. None of the main.dol edits in this guide utilize this plaintext, so it can be safely ignored. 

Click on a byte of data and type directly into it to edit it. When you do this in HxD, the text will turn red: 
<p align="center">
<img src="https://cdn.discordapp.com/attachments/830680358391250985/830691200671547402/Red_Text.png" width="675">




















