### Table of Contents

* [What You Need](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#what-you-need)
* [Instructions](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#instructions)
   * [Extracting CSMM](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#extracting-csmm)
   * [Editing the batch file](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#editing-the-batch-file)
   * [Moving the .cmpres file](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#moving-the-cmpres-file)
   * [Editing the .scene file](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#editing-the-scene-file)
* [Next Steps](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#next-steps)
* [Where to Go from Here](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/Editing-the-Fortune-Street-ISO#where-to-go-from-here)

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

#### Moving the .cmpres file
Our goals from here are to **swap in our environment**, then **edit the corresponding scene file to properly reference the new file**. This is
simple to do. Take your .cmpres file and **name it bg103_EN.cmpres**, then **copy it to** **\\\_working_directory\\DATA\\files\\bg\\langEN**.
You will be asked if you want to replace an existing file. Click **Yes** on that prompt.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image068.png"><br>
<sub><i>Your new file should be in the folder now, and you can tell because its Date Modified timestamp won't match the other files.</i></sub>
</p>

#### Moving the .scene file
Let's move onto the .scene file. Go up a couple directories to the **files** folder, then navigate to the **scene** folder. What we want to do is take the empty/template scene file from the **Helper Files zip** linked at the top of this document and replace the appropriate scene file that matches our new environment. Because we swapped the background in on *bg103_EN.cmpres*, let's **replace bg103.scene**. Take the helper .scene file, **name it bg103.scene**, then **replace the file by the same name in \\\_working_directory\\DATA\\files\\scene\\**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image070.png"><br>
<sub><i>Make sure to replace the same number of both bg and scene!</i></sub>
</p>

#### Editing the .scene file
Now we need to edit that .scene file to properly reference the model (or models) that we imported to the .brres file inside that .cmpres file. If you're using Notepad++, **right-click the bg103.scene file** and **choose Edit With Notepad++.**

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image071.png"><br>
<sub><i>If you prefer another text editor, just open the file in that program.</i></sub>
</p>

Inside the .scene file, we only need to update one part. Scroll down to the entry for **yourfirstmodel.rmdl**:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image072.png"><br>
<sub><i>The first mention is a label, so it's the filename entry we're after. Edit both though to keep things clear.</i></sub>
</p>

We need to edit the **Filename attribute** of this entry to **match the name of the 3D model(s) in our .brres file**. Luckily for us, everything we imported to the .brres file counts as one "model." *(You will need to separate out any models that you want to animate, but animation in BrawlCrate is beyond the scope of this guide.)*

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image073.png"><br>
<sub><i>Just name it like you see it in BrawlCrate!</i></sub>
</p>

**Save the bg103.scene file**. From here, we're ready to test it out! **Go back up four directories** to the csmm0.94 folder and open the **Windows** folder. **Open CustomStreetManager.exe**. Click **Set Input WBFS/ISO** and select an input ISO. [This ISO can be anything because it is basically ignored when the \_working_directory folder exists.]{.ul} Click **Set Output ISO** and name it something you will remember, since this will actually be our test ISO. Click **Go!**. Once the process is complete, **click Close** and **exit CSMM**.

**Now it is time to test it in Dolphin!!**

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image075.png"><br>
<sub><i>Click Open, find your ISO, load into the Colossus map, and see if it works!</i></sub><br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image077.png"><br>
<sub><i>If you see your custom environment, nicely done!</i></sub>
</p>

Next Steps
==========

If you'd like to learn how to create new 3D environments for the game, continue forward with our guide, [How to Create Custom 3D Environments](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments).

If you'd like to learn how to create new custom music for the game, continue forward with our guide, [How to Create Custom Music](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-Music).

Where to Go from Here
=====================

If you need help with anything, feel free to reach out! The best place
to reach out is on Discord: there are several active communities which
can help with the various aspects of mod-making.

**Nikkums' House** *(where the most active FS modding-related discussion
is taking place)*:\
<https://discord.gg/DE9Hn7T>

**For the latest Fortune Street modding tools:**\
<https://github.com/FortuneStreetModding>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>
