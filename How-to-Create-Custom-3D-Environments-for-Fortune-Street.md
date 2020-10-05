**Table of Contents**

* [About This Guide](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#about-this-guide)
* [Getting Set Up: Required Programs](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#getting-set-up-required-programs)
* [Blender](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#blender)
* [BrawlCrate](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#brawlcrate)
* [Editing the Fortune Street ISO](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#editing-the-fortune-street-iso)
* [Music](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#music)
* [Where to Go from Here](https://github.com/FortuneStreetModding/FortuneAvenue/wiki/How-to-Create-Custom-3D-Environments-for-Fortune-Street#where-to-go-from-here)

About This Guide 
================
This guide covers, in basic detail, the process for importing 3D environments and skyboxes to Fortune Street. While it is by no means a comprehensive guide on every possible issue that could come up during the process, it should serve well as a primer to the process. This guide covers the following topics:
* Pulling a model from the internet
* Sizing it appropriately and converting it to the correct format for Fortune Street
* Using BrawlCrate and NTCompress to import it to the ISO
* Creating and configuring custom music for your stage

This guide does not cover these topics:
* Ripping models from other games
* Environment animation
* Installing the various required programs.

Getting Set Up: Required Programs 
=========================
**-Current version of Blender** *(for editing 3D models)*:\
<https://www.blender.org/download/>

**-Autodesk FBX Converter** (for converting from .fbx to .dae):\
<https://www.autodesk.com/developer-network/platform-technologies/fbx-converter-archives>

**-Current version of BrawlCrate** *(to import, extract, and replace
files from the .brres files)*:\
<https://github.com/soopercool101/BrawlCrate/releases>

**-NTCompress.exe** *(Windows only, this is used to turn .brres files
into .cmpres and vice versa)*:\
<https://github.com/YYoshi241/NEWER-SMBW-LH-Scripts>

**-A text editor** *(to edit the .scene files)*. You can use whatever
you want, but I prefer Notepad++:\
<https://notepad-plus-plus.org/downloads/>

**-The helper files.** These include the **Castle Ground model** from
Peach's Castle that you can use as a size-guide in Blender, default
**Intro and Switch camera files** that work out of the box and can also
be edited in BrawlCrate, and a **thin/template .scene file** that you
can use to build up an entirely new scene, which is preconfigured to
work with the aforementioned camera files:\
<https://cdn.discordapp.com/attachments/696605668647370766/762411810295906354/fs-environment-helperfiles.zip>

**-An environment rip of some sort.** (*For the purposes of this guide,
I will be using Paradise Street from Super Monkey Ball 2):*\
<https://www.models-resource.com/gamecube/supermonkeyball2/model/33080/>

\-**Audacity** (for music editing):\
<https://www.audacityteam.org/download/>

\-**A soon-to-be-outdated version of CSMM, 0.94** *(for the shown method
of extracting and replacing files, not needed if you already have a
method of doing this that you are familiar with)*:\
<https://github.com/nikkiwritescode/CustomStreetManager/releases/download/0.94/csmm0.94_lite.zip>

Blender
==================

Start by **decompressing the environment file** (`GameCube - Super`
`Monkey Ball 2 - Paradise Street.zip`) to its own directory somewhere. 84
files will come out: an **.obj model**, a **.mtl file**, and 82 **.png
texture files**. Once that is done, open **Blender**. If you get the
splash screen, choose **General** under the *New File* column. If the
splash screen does not show, go to **File \> New \> General**. Once
you've done this, take a look at the **Collection pane** in the
top-right. In that pane, right-click the **Camera**, the **Cube**, and
the **Light** and click **Delete** on each of them so that the scene is
truly empty.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image001.png"><br>
<sub><i>A very empty scene.</i></sub>
</p>

Next, go to **File \> Import \> Wavefront (.obj)** and select the file
that came out of the environment box .zip above. It should simply be
named **Model.obj**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image003.png"><br>
<sub><i>Looking a bit grey. This is because Blender's viewport doesn't show textures by default.</i></sub>
</p>

The scene should come in completely gray. This is okay and is only
because the viewport, by default, shows all objects with solid shading.
To enable the textures, simply click the **Material Preview button** in
the upper-right corner of Blender's 3D viewport:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image004.png"><br>
<sub><i>Let there be textures!</i></sub>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image006.png"><br>
<sub><i>Woah!</i></sub>
</p>

This is great! But...you might have noticed that some of the textures
look a bit off. There is some black border below the net, as well as
some of that same weird border around the letters on the Monkey Café
sign in the back. This is totally fixable in Blender, but we can
actually ignore this here: we'll use the Alpha Function in BrawlCrate so
this won't show up in-game. In the long run, I've found that this is the
easiest way to handle it.

Moving onward! If you are using a standard three-button mouse and are
running Windows, the controls for the viewport are as follows:

**Rotate the camera**: click and hold the scroll wheel down and drag the
mouse around.\
**Move the camera around**: Shift + press and hold the scroll wheel down
and drag the mouse around.\
**Move the camera forward and backward**: Ctrl + click and hold the
scroll wheel down and drag the mouse around.\
**Camera zoom**: Scroll wheel up and down.

The first thing we need to do once we have the environment loaded is to
see how it compares to the size Fortune Street is expecting. In most
cases, Fortune Street will want an environment box that is [much
smaller]{.ul} than the one we are importing. As such, we need to measure
this and scale down to match what the game expects. Enter the *Peach's
Castle Ground model*: it is okay to go larger than this but try and be
in the same ballpark. Going dramatically higher is not likely to work in
my experience. To check, **import the Peach's Castle Grounds file** by
going to **File \> Import \> Collada (.dae)**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image008.png"><br>
<sub><i>That's tiny!</i></sub>
</p>

Once it imports, it will be selected automatically. It looks like it is
under the ground here so we can only see the selection outline. We want
this castle ground model to be smaller than everything else, but not
this much smaller. So, we need to shrink everything relative to it. Go
ahead and **delete the Castle Ground file**, we will reimport it later.
You can do so by using the **Shift key** and **selecting the Armature as
well as the stuff inside it**, then **right clicking the selection** and
choosing **Delete**:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image009.png"><br>
<sub><i>Yeet thyself from my collection, ground.</i></sub>
</p>

**Click back into the viewport** somewhere to make sure that pane is
active, then **press the A key** to **select all the Meshes**. On the
right side of the Viewport, **click the icon that looks like a square
with brackets around it** to open the **Object Properties pane**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image011.png"><br>
<sub><i>Object Properties!</i></sub>
</p>

From here, we can scale things down. However, in order to do so, you
need to use the **Alt** key. Just typing a number and pressing enter
will only apply the value to one of the selected objects, but pressing
**Alt + Enter** applies it to all of them. Try changing this to **0.25**
in each of the **Scale X**, **Scale Y**, and **Scale Z** boxes, pressing
**Alt + Enter** to confirm each of the values. If you mess up, **Ctrl +
Z** to undo works.

**Import the Castle Grounds** again as you did above and observe.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image012.png"><br>
<sub><i>Better!</i></sub>
</p>

This is in the right direction and I feel good about starting here at
least. One thing though, I'd like to rotate the environment so that the
player is facing the Monkey Café as it is in the actual game. The camera
in-game is going to face the direction of that path. I've drawn the
arrows on the next image to illustrate the direction of the camera and
the type of rotation we're going to have to do to get this to line up.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image014.png"><br>
<sub><i>It's really hard to see here, but the path is pointing northeast, the same direction as the arrow near the net.</i></sub>
</p>

**Delete the Castle Grounds object** again, **click into the Viewport**,
and **press A** again to **select all the Meshes** in the scene. To
figure out which direction we need to go, some trial-and-error is
needed. Hold **Alt**, then **click into the Rotation X**, **Rotation
Y**, or **Rotation Z** fields in the **Object Properties pane** and
**drag left** and **right** to test that axis. If you have the wrong
direction, press **Ctrl + Z** and try the next one. From my own
experiments, I found that we need to go **-90** on the **Rotation Z**
axis.

**Make that change**, then **import the Castle Grounds** again to see if
it is what we expect. I've (poorly) traced the outline in this next
screenshot to make it easier to see, but it does look correct.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image016.png"><br>
<sub><i>Woo!</i></sub>
</p>

It's a little far back though. Let's move it slightly forward by moving
the environment the opposite direction of the Monkey Café. **Delete the
Castle Grounds object** again, **click into the Viewport**, make sure
you are in **Object Mode**, then **press A** to **select all the
Meshes**. Click the **Move tool** on the left side of the Viewport, and
**use the** **Gizmo** in the middle to move the environment a bit in
that direction. **Click the green arrow** and **drag away from the
Café**. Do your best to estimate an amount that will allow that road to
overlap the net approximately halfway.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image018.png"><br>
<sub><i>Grab the green arrow and drag it.</i></sub>
</p>

I ended up going about **-2.5m** on the **Location Y** axis, if it helps
to know that. **Import the Castle Ground** file again and see where we
are. *(Outlined here again for ease of viewing)*

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image019.png"><br>
<sub><i>This is close!</i></sub>
</p>

*(Editor's Note: Although I had correctly aimed for the middle of the
road, in-game it looked like I had gone too far, the camera was sitting
on the far side of the tennis court. Feel free to adjust and experiment
with yours to achieve better results!)* If you're happy with your setup,
let's proceed with locking in our changes. We want the **Location** and
**Rotation** values to read **(0,0,0)** and **Scale** to read
**(1,1,1)** instead of the modified values they have now. Go ahead and
**delete the Castle Ground object** again, **click into the Viewport**,
then **press A** to **select all Meshes**. Make sure you are in **Object
Mode**, then press **Ctrl + A** to bring up the **Apply** **menu** and
choose **All Transforms**. The values in the **Object Properties pane**
should **return to their default values** mentioned above.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image021.png"><br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image023.png"><br>
<sub><i>Back to defaults!</i></sub>
</p>

Now that this has been done, we're ready to begin the process of saving
and exporting the file.

First, **pack the textures into the .blend file** so they don't get
lost. Go to **File \> External Data \> Pack All into .blend**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image024.png"><br>
</p>

At the bottom of the window, you should see a prompt telling you the
files have been packed. This embeds them into the .blend file so it
doesn't rely on any external paths. This makes the file portable,
shareable, and easier to deal with in general.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image025.png"><br>
<sub><i>The dark deed you have requested is done.</i></sub>
</p>

Next, we want to **separate everything by its material**. This is
because BrawlCrate reads textures on a per-object basis. So rather than
the six objects we have now, we need each polygon that has its own
texture to be a separate item. In the image below, the first three would
work fine since the objects only have one Material, but the last one
would not as it is one Object with five materials.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image027.png"><br>
</p>

Luckily, Blender has a button for this. Use the drop-down menu in the
top-left of the 3D Viewport to **switch to Edit Mode**, then under the
**Mesh** menu, select **Separate \> By Material**. It may take a moment,
but when it completes you should see a lot of objects in the Collection
pane. This is exactly what we want.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image028.png"><br>
<sub><i>Split by Material is a little unwieldy, but it's going to make things work a lot better in BrawlCrate.</i></sub>
</p>

Looking at the Mesh though...there's something here that isn't right. If
we compare what we see in Blender with what it looks like in its actual
game, Super Monkey Ball 2, you'll see that there is a lot of untextured
white mesh here.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image031.png"><br>
<sub><i>What we see in Blender</i></sub>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image032.png"><br>
<sub><i>What it looks like in-game. Notice this should be dark and semi-transparent.</i></sub>
</p>

It is possible to make this look correct but doing so is outside the
scope of this guide. At this point, I recommend that we delete this part
of the mesh and move on. I understand this is not ideal, and but I spent
many hours trying to make this work and eventually decided that this was
the better path. If later you come back and figure this out, let me know
and I'll add your information here and give you credit for it!

All that shadowing mesh is one object, **all.032**. You can either grab
it by **clicking on it in the Scene Collection pane**, or by going to
**Object Mode** then **clicking it in the Viewport**. You may need to
click it more than once until it has a yellow outline. Once it is
selected, **right-click it in the Scene Collection pane** and choose
**Delete**. This is good enough for now.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image034.png"><br>
<sub><i>It's fiiiiine. Right, guys?</i></sub>
</p>

From here, we're ready to save and export. **Save the .blend file**
somewhere you will know where to find it by using **File \> Save**, then
**click into the Scene Collection pane** and **press A** **to select
everything**. Then go to **File \> Export \> FBX (.fbx)**. On this
screen, **change the Path Mode to Copy** and **click the tiny button**
just to the right of that menu to enable embedding of textures. Next,
**deselect all Object Types** except **Mesh**, then under **Armature**,
**uncheck Add Leaf Bones**. Name the file and save it somewhere you will
be able to find it.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image036.png"><br>
<sub><i>Do all these things before you export!</i></sub>
</p>

Now, open **Autodesk FBX Converter** and **add the .fbx file** you just
exported as a **Source file**. Change the **Destination Format** to
**DAE Collada**, then click **Convert**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image038.png"><br>
<sub><i>This is a lot of arrows, but it should show Converted in the end.</i></sub>
</p>

Once this has been done, a **.dae file with the same filename** should
appear in the same directory as the source .fbx file. A **folder with
the same name but with a .fbm suffix** should also appear, containing
the scene's 82 texture files. These are ready to **import to
BrawlCrate**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image040.png"><br>
<sub><i>The .dae file and the textures inside the .fbm folder can be imported to BrawlCrate. Textures first. We'll handle this in the next section.</i></sub>
</p>

BrawlCrate
=====================

In BrawlCrate, **create a new BRRES file** by choosing **File \> New \>
Archives \> BRRES Resource Pack**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image041.png"><br>
<sub><i>New file ahoy!</i></sub>
</p>

Once done, a **NewBRRESNode** should appear in the list on the left
side. To add textures to it, **right-click that node**, then go to
**Import \> Textures**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image043.png"><br>
<sub><i>Import the textures before the model so they apply correctly. No clue if it works the other way around or not actually!</i></sub>
</p>

Go to the .fbm folder that was created earlier and **select all 82
textures**. Unfortunately, this part gets tedious and there is no way
around it. For each of the 82 textures, **change the Format to CMPR**
and click **Okay**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image044.png"><br>
<sub><i>You need to do this n times where n is the number of textures you have.</i></sub>
</p>

Once that is complete, go ahead and save the file. Click **File \>
Save** and place it somewhere. Next, it's time to import the model.
**Right-click the main node**, then click **Import \> Models**. Find and
select **the .dae file** we exported from Autodesk FBX Converter.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image045.png"><br>
<sub><i>Now, import the model.</i></sub>
</p>

On import, make sure the **model** **Version is 11**. That one is [100%
required]{.ul} as it affects the way the model is saved. I believe that
most of the other settings are optional, but here are the settings I use
if you would like to match them. Click **Okay** when you're ready.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image047.png"><br>
<sub><i>My settings. As this process is further optimized, it may come out later that some other settings are more optimal, but for now I at least know that these work.</i></sub>
</p>

You should now see the model appear both in the list, and in the preview
panel in the bottom right. This is good! We now need to change some
settings in its default shader to be compatible with Fortune Street.
**Click the + sign** to the left of the model, then **expand Shaders \>
Shader 0 \> Stage0**. Select **Stage0**.

In the upper-right corner, you should see a list of options. Some of
these options exist under multiple headers, so be careful to choose the
correct ones. Under **bTEV Color Output**, change **Scale** from
**MultiplyBy4** to **MultiplyBy2**. We may need to bump this down to
**MultiplyBy1** in some cases, but in almost all cases that I have seen
so far, **MultiplyBy4** results in a very bright and washed out image.

Next, scroll down and under **cTEV Alpha Output**, change **Selection
C** to **Zero** and **Selection D** to **TextureAlpha**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image048.png"><br>
<sub><i>bTEV Color Output Scale \> MultiplyBy2, and cTEV Alpha Output C \> Zero and D \> TextureAlpha.</i></sub>
</p>

Now, we have another bit of tedium ahead of us. We haven't yet dealt
with the transparency issue we mentioned earlier, so there are still
black borders around everything that should be partially transparent.
*(You can see this by right-clicking the model and choosing Preview,
though the controls to navigate the viewport are different than
Blender's are and explaining them fully here is outside the scope of
this guide. You can see a detailed explanation of the controls by
clicking the arrow at the top of the Advanced Model Editor window, then
choosing the View menu \> Help.)*

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image050.png"><br>
<sub><i>Ewww, no. Fix it!</i></sub>
</p>

The transparency issue is, unfortunately, fixed on a texture-by-texture
basis. It's not actually dealt with on the texture files themselves, but
rather on the model's materials. The model should contain a material for
each texture, and it is on these materials that you can configure the
**Alpha Function**.

It goes like this: for each material that looks like it should be
partially or fully transparent, **change the following Alpha Function
properties**:

**Ref0:** 128\
**Comp0:** GreaterOrEqual\
**Ref1:** 255\
**Comp1:** LessOrEqual

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image052.png"><br>
<sub><i>You can tell transparency is involved when this checkerboard pattern shows up. Though, sometimes transparency can also be represented by purely black pixels or purely white ones. Regardless, don't edit any of these settings if no parts of it are transparent! You'll get weird results if you do.</i></sub>
</p>

Now, when you right-click the model and choose Preview, you should see a
mostly-correct-looking scene!

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image054.png"><br>
<sub><i>Holy carp! It looks a little dark, but it often does versus the actual game. We need to see it in-game to know if we should bump its MultiplyBy value to 4 or not.</i></sub>
</p>

Now that it looks okay, let's **add the Intro and Switch camera files**.
You can do this by **right-clicking the main node**, then choosing
**Import \> Scene Settings**, then choosing **the .scn0 files in the
Helper Files zip** linked at the top of this document.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image056.png"><br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image057.png"><br>
<sub><i>Notice that I named my file bg003_EN.brres. This is not required yet -- bg003_EN.brres is the file that contains Peach's Castle's background for the US version, Fortune Street. The country code will vary for other versions of this game. Boom Street's English language version, if I am not mistaken, uses \_UK. Your version may use a different code depending on your Wii System Language. For Fortune Street, however, it is always \_EN.</i></sub>
</p>

Finally, **save the BRRES file** by going to **File \> Save**. Now, we
need to get it **compressed into a .cmpres file** that we can then
**swap into a Fortune Street ISO**. We use **NTCompress.exe** for this.
**Copy the ntcompress.exe file** to the same directory as the .brres
file you just saved, and **open a PowerShell window to that directory**.
An easy way to do this in Windows 10 is to **hold Shift**, then
**right-click in the empty space** next to the .brres and ntcompress.exe
files, then choose **Open PowerShell window here** in the context menu.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image059.png"><br>
<sub><i>I really like this shortcut a lot. Who knew that modding Fortune Street would turn you into a Windows power user? (Note: Command Prompt works just as well in this case. The commands we use will be the same.)</i></sub>
</p>

Once you have a PowerShell window open, you need to **type a command
to** **invoke ntcompress.exe** and tell it to **compress bg003_EN.brres
into bg003_EN.cmpres**. The command to do this is as follows:

`.\ntcompress.exe -l bg003_EN.brres -o bg003_EN.cmpres`

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image061.png"><br>
<sub><i>I think the arrows are helpful in understanding what this is actually doing, aren't they?</i></sub>
</p>

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image062.png"><br>
<sub><i>Now we have a bg003_EN.cmpres file to swap into an ISO!</i></sub>
</p>

Editing the Fortune Street ISO
=========================================

There are two main goals of this section: **to replace one of the
default environment files with our new .cmpres file**, and **to edit the
corresponding .scene file to reference the new model**. If you already
know how to replace files on disc, you can skip this page, even if your
method is different than the one outlined. Any method of file swapping
is valid if it works, and I am only showing off CSMM for this because it
is the method that I am most familiar with, given that I wrote the
program. It is the method I personally use, but other valid methods of
swapping files into Wii discs include using WIT directly or using a
program called WiiScrubber.

For CSMM, unzip the file linked at the top of this document and navigate
to the **Windows** folder. Find the
`\_windowspatchscript_compileDisc.bat` file and **right-click it**,
then choose **Edit**. This should open it in Notepad.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image064.png"><br>
<sub><i>This line is responsible for removing the extracted files after the disc recompiles. We want to remove this, so those files stay and become reusable.</i></sub>
</p>

**Remove the third line** starting with \@RD, then **save the file. Open
CustomStreetManager.exe** and **click Set Input WBFS/ISO**. Find your
unmodified Fortune Street ISO, select it, then **click Open**. Next,
**click Set Output ISO**, name it something, and click **Save**. We will
not actually use this ISO, so feel free to delete it as soon as this
process completes. Finally, **click Go!**. This will take a moment, but
once complete, **click Close** and CSMM will exit. **Go up a directory**
(out of the Windows folder, back to the csmm0.94 folder above it) and
you will find a **\_working_directory folder**. **This contains the
Fortune Street filesystem**, so you can edit the files in Windows
natively, then compress them back into an ISO when you are ready to do
so! [Each time you click Go in CSMM when the \_working_directory folder
exists, it simply skips extraction and compresses the files that already
exist in that folder.]{.ul} Handy!

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image066.png"><br>
<sub><i>Your .cmpres file will now replace one of the environment files in \_working_directory\DATA\files\bg\langEN</i></sub>
</p>

Our goals from here are to **swap in our environment**, then **edit the
corresponding scene file to properly reference the new file**. This is
simple to do. Take your .cmpres file and **name it bg103_EN.cmpres**,
then **copy it to** **\\\_working_directory\\DATA\\files\\bg\\langEN**.
You will be asked if you want to replace an existing file. Click **Yes**
on that prompt.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image068.png"><br>
<sub><i>Your new file should be in the folder now, and you can tell because its Date Modified timestamp won't match the other files.</i></sub>
</p>

Let's move onto the .scene file. Go up a couple directories to the
**files** folder, then navigate to the **scene** folder. What we want to
do is take the empty/template scene file from the **Helper Files zip**
linked at the top of this document and replace the appropriate scene
file that matches our new environment. Because we swapped the background
in on *bg103_EN.cmpres*, let's **replace bg103.scene**. Take the helper
.scene file, **name it bg103.scene**, then **replace the file by the
same name in \\\_working_directory\\DATA\\files\\scene\\**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image070.png"><br>
<sub><i>Make sure to replace the same number of both bg and scene!</i></sub>
</p>

Now we need to edit that .scene file to properly reference the model (or
models) that we imported to the .brres file inside that .cmpres file. If
you're using Notepad++, **right-click the bg103.scene file** and
**choose Edit With Notepad++.**

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image071.png"><br>
<sub><i>If you prefer another text editor, just open the file in that program.</i></sub>
</p>

Inside the .scene file, we only need to update one part. Scroll down to
the entry for **yourfirstmodel.rmdl**:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image072.png"><br>
<sub><i>The first mention is a label, so it's the filename entry we're after. Edit both though to keep things clear.</i></sub>
</p>

We need to edit the **Filename attribute** of this entry to **match the
name of the 3D model(s) in our .brres file**. Luckily for us, everything
we imported to the .brres file counts as one "model." *(You will need to
separate out any models that you want to animate, but animation in
BrawlCrate is beyond the scope of this guide.)*

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image073.png"><br>
<sub><i>Just name it like you see it in BrawlCrate!</i></sub>
</p>

**Save the bg103.scene file**. From here, we're ready to test it out!
**Go back up four directories** to the csmm0.94 folder and open the
**Windows** folder. **Open CustomStreetManager.exe**. Click **Set Input
WBFS/ISO** and select an input ISO. [This ISO can be anything because it
is basically ignored when the \_working_directory folder exists.]{.ul}
Click **Set Output ISO** and name it something you will remember, since
[this will actually be our test ISO]{.ul}. Click **Go!**. Once the
process is complete, **click Close** and **exit CSMM**.

**Now it is time to test it in Dolphin!!**

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image075.png"><br>
<sub><i>Click Open, find your ISO, load into the Colossus map, and see if it works!</i></sub><br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image077.png"><br>
<sub><i>If you see this, nicely done!</i></sub>
</p>

Though it isn't perfect, you now have the tools you need to go back and
fix this up the way you'd like, or you can start anew from here with a
new model. For example, if you'd like to move the camera back a bit to
focus more on the tennis court, you could move the environment the
opposite way we did earlier in Blender, re-export to FBX, use FBX
Converter to convert it to .dae, reimport the .dae file to BrawlCrate,
fix the Shader settings, add the Alpha Function settings to all
materials that need it, save the .brres file, compress back to .cmpres,
transfer the file into the bg\\langEN folder, compress an ISO from it,
and test it.

Music
================

| BG or Scene Number| Associated Map Name| Environment Swaps Work?| Associated Music Filename  |
|:-----------------:|:------------------:|:----------------------:|:--------------------------:|
|        001        | Yoshi's Island     |           No           | 20_BGM_MAP_YOSHI.brstm     |
|        002        | Mario Circuit      |           Yes          | 21_BGM_MAP_CIRCUIT.brstm   |
|        003        | Peach's Castle     |           Yes          | 22_BGM_MAP_PEACH.brstm     |
|        004        | Mario Stadium      |           Yes          | 23_BGM_MAP_STADIUM.brstm   |
|        005        | Delfino Plaza      |           Yes          | 24_BGM_MAP_DOLPIC.brstm    |
|        006        | Super Mario Bros.  |           Yes          | 25_BGM_MAP_SMB.brstm       |
|        007        | Bowser's Castle    |           Yes          | 26_BGM_MAP_KOOPA.brstm     |
|        008        | Starship Mario     |           Yes          | 27_BGM_MAP_STARSHIP.brstm  |
|        009        | Good Egg Galaxy    |           Yes          | 28_BGM_MAP_EGG.brstm       |
|        101        | Castle Trodain     |           Yes          | 29_BGM_MAP_TRODAIN.brstm   |
|        102        | Ghost Ship         |           Yes          | 30_BGM_MAP_GHOSTSHIP.brstm |
|        103        | Colossus           |           Yes          | 31_BGM_MAP_MAJINZOU.brstm  |
|        104        | Mt. Magmageddon    |           No           | 32_BGM_MAP_SINOKAZAN.brstm |
|        105        | Slimenia           |           Yes          | 33_BGM_MAP_SLABACCA.brstm  |
|        106        | Robbin Hood Ruins  |           Yes          | 34_BGM_MAP_KANDATA.brstm   |
|        107        | Alefgard           |           Yes          | 35_BGM_MAP_ALEFGARD.brstm  |
|        108        | Alltrades Abbey    |           Yes          | 36_BGM_MAP_DHAMA.brstm     |
|        109        | The Observatory    |           Yes          | 37_BGM_MAP_ANGEL.brstm     |

###### *The music files that correspond with each map. If you would like to follow along with the above environment in the Colossus slot, you should replace 31_BGM_MAP_MAJINZOU.brstm.*

Now we move onto music, a surprisingly important aspect for making
custom environments feel truly new. All the .brstm files in this section
can be found in the **\\files\\sound\\stream** directory. The main file
for each environment's BGM can be found in the table above, but there
are a few more files you should keep in mind if you really want to alter
the feeling of the game:

**12_BGM_CHANCECARD.brstm** -- Chance Card music, heard when choosing a
chance card\
**13_BGM_STOCK.brstm** -- Stockbroker theme, heard when buying stocks\
**14_BGM_AUCTION.brstm** -- Auction theme, heard while an auction is active.

These three themes are global, meaning if you swap in multiple maps, you
can still only have one of each theme. But...if you're only putting one
environment into your ISO, these themes can really add a lot to the
experience. The method for editing each file is the same, you only need
to find multiple themes if you want to swap all of them.

So let's finally create a theme for our new environment box! We'll use
the Monkey Tennis 2: Normal Court 2 theme so it fits the environment we
configured above. You can find a short game rip of it (and a ton of
other music, it is an excellent source for this!) on Kingdom Hearts
Insider:
<https://downloads.khinsider.com/game-soundtracks/album/super-monkey-ball-2/Monkey%2520Tennis%2520-%2520Normal%2520Court%25202.mp3>

**Download the MP3 file above** and save it somewhere, then **open it in
Audacity**. Press **Ctrl + A** to select the entirety of the waveform,
then go to **Effect -\> Normalize** and set **Normalize peak amplitude
to 0.0 dB**, then click **OK**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image080.png"><br>
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image082.png">
</p>

We're normalized to 0, and we're going to go with this, but if you find
that the music is too loud or too quiet, you can **Amplify** it in
either direction by choosing **Effect \> Amplify**. On this screen, if
you **type 1** into the **Amplification box** it will **increase the
volume of music by 1db**. At that point, you can click OK then go to
**Effect \> Repeat Amplify** to **add 1dB at a time** until it is a
volume in-game that you are satisfied with. Alternatively, you can
**type -1** into the box to **decrease its volume by 1dB at a time**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image083.png"><br>
<sub><i>This isn't necessary in our case but a good thing to know how to do. You can also go negative here if the music is too loud.</i></sub>
</p>

When you're ready, go to **File \> Export \> Export as WAV**. Save the
file somewhere and **click OK** on the metadata screen -- that doesn't
matter for our purposes here one way or the other.

Now, **open BrawlCrate**.

**Create a new .brstm file** by going to **File \> New \> BRSTM Audio
Stream**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image084.png"><br>
</p>

This option will open an **Open File dialog**. Find the **.WAV file**
you just exported and **open it**. On this screen, our objective will be
to configure a seamless loop that will play forever without being
obvious to the player that it is looping. This is simple enough: [try to
set the start and end keyframes to the same beat on either side]{.ul}.
Once they are lined up well enough, the loop will be ready to save and
load into Fortune Street. The below is an overview of the BrawlCrate
music window:

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image085.png"><br>
</p>

If you would like to take a moment and figure this out on your own, feel
free! Otherwise, continue forward: for this theme, the values of **0 for
Start** and **2043166 for End** will provide the seamless loop that we
are looking for. If you check the Loop box in the lower-left corner,
then move the playback marker somewhere between the start and end
values, you can test the loop for yourself. Click **Okay** when you are
satisfied with the result. From here, **click File \> Save** to **save
the .brstm file** somewhere.

Per the chart above, for the Colossus map slot, name this file
**31_BGM_MAP_MAJINZOU.brstm** and copy it to **files\\sound\\stream**.
When prompted, replace the existing file.

When you're done replacing all your music files *(we did the map BGM
here, but you can also do the aforementioned Chance Card, Stockbroker,
and Auction music too),* we have one more fix to apply. **Go up a
directory** to the **sound** folder and **open Itast.brsar** with
BrawlCrate.

In this file we only need to change...anything. It sounds weird, but we
can do anything we want in this file, we just need to do something. For
example, **scroll down and expand the BGM folder**. Inside that folder,
**select SAVELOAD**, then in the panel on the right **under RSAR Sound,
increase the volume by 1 to 81**. Go to **File \> Save**, then **close
out of BrawlCrate**.

<p align="center">
<img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/image087.png"><br>
</p>

This is done because doing so after replacing sound files, for whatever
reason, fixes an issue where the music just stops after one loop and the
game continues in silence. This procedure allows the song to loop as we
expect it to.

From here, you're ready to compress your ISO back up, load it into
Dolphin, and test it out!

Where to Go from Here
================================

If you need help with anything, feel free to reach out! The best place
to reach out is on Discord: there are several active communities which
can help with the various aspects of mod-making.

**Nikkums' House** *(where the most active FS modding-related discussion
is taking place)*:\
<https://discord.gg/DE9Hn7T>

**Brawl Knowledge Compendium** *(for help with BrawlCrate)*:\
<https://discord.gg/s7c8763>

**Custom Brawl Modding** *(for help with all non-Fortune-Street-specific
aspects of the modding process)*:\
<https://discord.gg/GbxJhbv>

**OpenVFX: The Blender Hub** *(for help with Blender)*:\
<https://discord.gg/blender>

**For the latest Fortune Street modding tools:**\
<https://github.com/FortuneStreetModding>

**Additional Fortune Street discussion:**\
<https://gamefaqs.gamespot.com/boards/632973-fortune-street>
