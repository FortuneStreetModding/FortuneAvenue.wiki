### Table of Contents

* [What You Need](#what-you-need)
* [Instructions](#instructions)
   * [Extracting CSMM](#extracting-csmm)
   * [Editing the batch file](#editing-the-batch-file)
   * [Recompressing the ISO](#Recompressing-the-ISO)
* [Next Steps](#next-steps)

### What You Need:
**A soon-to-be-outdated version of CSMM, 0.94:**<br>
<https://github.com/nikkiwritescode/CustomStreetManager/releases/download/0.94/csmm0.94_lite.zip>

**The helper files:**<br> 
<https://cdn.discordapp.com/attachments/696605668647370766/762411810295906354/fs-environment-helperfiles.zip>

**Notepad++:** (or any text editor for editing .scene files)<br>
<https://notepad-plus-plus.org/downloads/>

### Instructions:
There are two main goals of this section: **to replace one of the default environment files with a new .cmpres file**, and **to edit the
corresponding .scene file to reference the new model**. If you already know how to replace files on disc, you can skip this page, even if your
method is different than the one outlined. Any method of file-swapping is valid if it works, and I am only showing off CSMM for this because it
is the method that I am most familiar with, given that I wrote the program. It is the method I personally use, but other valid methods of
swapping files into Wii discs include using WIT directly or using a program called WiiScrubber.

#### Extracting CSMM
For CSMM, unzip the file linked at the top of this document and navigate to the **Windows** folder. Find the `\_windowspatchscript_compileDisc.bat` file and **right-click it**, then choose **Edit**. This should open it in Notepad.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image064.png"><br>
<sub><i>This line is responsible for removing the extracted files after the disc recompiles. We want to remove this, so those files stay and become reusable.</i></sub>
</p>

#### Editing the batch file
**Remove the third line** starting with \@RD, then **save the file. Open CustomStreetManager.exe** and **click Set Input WBFS/ISO**. Find your
unmodified Fortune Street ISO, select it, then **click Open**. Next, **click Set Output ISO**, name it something, and click **Save**. We will
not actually use this ISO, so feel free to delete it as soon as this process completes. Finally, **click Go!**. This will take a moment, but
once complete, **click Close** and CSMM will exit. **Go up a directory** (out of the Windows folder, back to the csmm0.94 folder above it) and
you will find a **\_working_directory folder**. **This contains the Fortune Street filesystem**, so you can edit the files in Windows
natively, then compress them back into an ISO when you are ready to do so! Each time you click Go in CSMM when the \_working_directory folder
exists, it simply skips extraction and compresses the files that already exist in that folder. Handy!

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image066.png"><br>
<sub><i>Your .cmpres file will now replace one of the environment files in \_working_directory\DATA\files\bg\langEN</i></sub>
</p>

From here, you can swap whichever files in you would like. 

#### Recompressing the ISO
Once you've copied your files into their appropriate directories, you're ready to recompress the ISO and test it out in Dolphin. Go back to the **Windows** folder and **open CustomStreetManager.exe**. Click **Set Input WBFS/ISO** and select an input ISO. **This ISO can be anything because it is basically ignored when the \_working_directory folder exists.** Click **Set Output ISO** and name it something you will remember, since this will actually be our test ISO. Click **Go!**. Once the process is complete, **click Close** and **exit CSMM**. The resultant ISO is ready for testing.

Next Steps
==========

If you'd like to learn how to create new 3D environments for the game, continue forward with our guide, [Creating Custom Environments with Blender and BrawlCrate](Creating-Custom-Environments-with-Blender-and-BrawlCrate).

If you'd like to learn how to create new custom music for the game, continue forward with our guide, [Creating Custom Looping Music with Audacity and BrawlCrate](Creating-Custom-Looping-Music-with-Audacity-and-BrawlCrate).

If you need help with anything, feel free to reach out! The best place to reach out is on Discord: there are several active communities that can help with the various aspects of mod-making.

**Nikkums' House** *(where the most active FS modding-related discussion
is taking place)*:\
<https://discord.gg/DE9Hn7T>

**For the latest Fortune Street modding tools:**\
<https://github.com/FortuneStreetModding>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>
