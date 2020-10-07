## Table of Contents

* [Introduction](#introduction)
* [The Basics](#the-basics)
   * [Required Tiles](#required-tiles)
   * [Explanation of Global Map Values](#explanation-of-global-map-values)
   * [Map Limitations](#map-limitations)
   * [Districts](#districts)
   * [The Property Pane](#the-property-pane)
   * [Vacant Plots](#vacant-plots)
   * [Event Spaces](#event-spaces)
* [Tile Positioning](#ii-position)
* [Waypoints](#iii-waypoints)
* [Funny Tricks](#funny-tricks)
* [Next Steps](#next-steps)

## Introduction
This guide was originally written by @TigerHelper on the GameFAQs forum. We have converted this document to Wiki format, and in the process, it was rewritten for clarity. If something is unclear and you would like to refer to the original document, you can find the original upload here, on [Google Drive](https://drive.google.com/file/d/1Vmd0CPar7lAUAWDIMNAJNdf28069aE16/view?usp=sharing).

## The Basics
### Required Tiles 
To get a map to work, you will always need at least one of each of the following:

<table>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--000.jpg"></td>
   <td>A Bank tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--001.jpg"></td>
   <td>A Take-A-Break tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--002.jpg"></td>
   <td>An Arcade tile</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--003.jpg"></td>
   <td>A Boon tile</td>
</tr>
</table>

The Bank tile will automatically appear as Square ID 0. (The number in the upper-right corner of the tile is its ID number.) These tiles are required because chance cards depend on them: for example, card 45 will warp you to the Take a Break space if you roll a 1, 3, or a 5, but will warp you to an Arcade tile if you roll a 2, 4, or a 6. Card 125 may warp you to a Boon tile similarly.

### Explanation of Global Map Values
<table>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--009.png"></td>
   <td><b>Initial Cash</b> is the amount of Ready Cash each player begins the game with. It can be set to any value between 0 and 65,000.</td>
</tr>
<tr>
   <td>HONK</td>
   <td><b>Target Amount</b> is the Net Worth required to win the game on this map by default.</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--007.png"></td>
   <td><b>Base Salary</b> is the minimum amount your character will receive for bringing all Suits to the bank.</td>
</tr>
<tr>
   <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--008.png"></td>
   <td><b>Salary Increment</b> is the number added to Base Salary for each level reached. For example, if your Base Salary is 500 and your Salary Increment is 200, then Level 1 would be 700, Level 2 would be 900, Level 3 would be 1100, and so on.</td>
</tr>
<tr>
   <td>HONK</td>
   <td><b>Maximum Dice Roll</b> is the highest number that players can roll on your map. This number can be any whole number less than 9. (Note: the number *can* be 9, but this setting is known to crash the game.)</td>
</tr>
</table>

### Map Limitations
**Limitations** are important to keep in mind as going over these limits can cause the game to freeze.

Each map must have:
* Fewer than 85 tiles
* Fewer than 12 districts
* No fewer than 3, and no greater than 6, properties or vacant plots per district.

### Districts
<table>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--012.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--013.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--014.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--015.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--016.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--017.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--018.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--019.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--020.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--021.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--022.jpg"></td>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--023.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center><b>A</b></td>
      <td width = 200em, align=center><b>B</b></td>
      <td width = 200em, align=center><b>C</b></td>
      <td width = 200em, align=center><b>D</b></td>
      <td width = 200em, align=center><b>E</b></td>
      <td width = 200em, align=center><b>F</b></td>
      <td width = 200em, align=center><b>G</b></td>
      <td width = 200em, align=center><b>H</b></td>
      <td width = 200em, align=center><b>I</b></td>
      <td width = 200em, align=center><b>J</b></td>
      <td width = 200em, align=center><b>K</b></td>
      <td width = 200em, align=center><b>L</b></td>
   </tr>
</table>

### The Property Pane
<table>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--010.png"></td>
      <td>To set the District of the Shop or Vacant Plot, enter a number between 0 and 11 into the District / Destination Square ID field.</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--011.png"></td>
      <td>The property then can be configured via the Shop Model dropdown. Click on (empty) and select something in the scrolling list. Doing so will automatically fill the Initial Value, Initial Shop Payment Price, and Yield fields.</td>
   </tr>
   <tr>
      <td><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--024.png"></td>
      <td>Though the fields are filled automatically, both the Initial Value and the Initial Shop Payment Price fields can be modified independently from here.</td>
   </tr>
</table>

### Vacant Plots
<table>
   <tr>
      <td width = 100em><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--025.jpg"></td>
      <td><b>Vacant Plots</b> do not need a Shop Model entry -- simply leave it as (empty), set the District / Destination Square ID to 255, and set the Initial Value & Initial Shop Payment Price values to 65535.</td>
   </tr>
</table>

### Suits
When a player walks over these tiles, they obtain the associated suit. When a player lands on these tiles, they are allowed to choose a chance card.
<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--027.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--028.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--029.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--030.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Suit: Spade</td>
      <td width = 200em, align=center>Suit: Heart</td>
      <td width = 200em, align=center>Suit: Diamond</td>
      <td width = 200em, align=center>Suit: Club</td>
   </tr>
</table>

### Change of Suits
When a player walks over these tiles, they are granted the suit shown. In addition, however, the suit shown changes to the next shape in order. The shapes change in the order shown, from left to right: Spade becomes Heart, Heart becomes Diamond, Diamond becomes Club, and Club becomes Spade again.
<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--031.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--032.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--033.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--034.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Change of Suit: Spade</td>
      <td width = 200em, align=center>Change of Suit: Heart</td>
      <td width = 200em, align=center>Change of Suit: Diamond</td>
      <td width = 200em, align=center>Change of Suit: Club</td>
   </tr>
</table>

### Other Event Tiles

<table>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--026.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--035.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--036.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--037.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Venture</td>
      <td width = 200em, align=center>Take-A-Break</td>
      <td width = 200em, align=center>Boon</td>
      <td width = 200em, align=center>Boom</td>
   </tr>
   <tr>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--038.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--039.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--040.jpg"></td>
      <td width = 200em, align=center><img src="https://raw.githubusercontent.com/wiki/FortuneStreetModding/FortuneAvenue/images/fsuserguide/image--041.jpg"></td>
   </tr>
   <tr>
      <td width = 200em, align=center>Stockbroker</td>
      <td width = 200em, align=center>Roll Again</td>
      <td width = 200em, align=center>Arcade</td>
      <td width = 200em, align=center>Cannon</td>
   </tr>
</table>

Next space to think about are event spaces. Here is a full list of them :

- _Venture_
(Triggers Chance Cards)
- _Suit : Spade_
(Obtain Spade Suit)
- _Suit : Heart_
(Obtain Heart Suit)
- _Suit : Diamond_
(Obtain Diamond Suit)
- _Suit : Club_
(Obtain Club Suit)
- _Change Of Suit : Spade_
(Obtain Spade Suit, Spade becomes Heart)


- _Change Of Suit : Heart_

(Obtain Heart Suit, Heart becomes Diamond)

- _Change Of Suit : Diamond_

(Obtain Diamond Suit, Diamond becomes Club)

- _Change Of Suit : Club_

(Obtain Club Suit, Club becomes Spade)

- _Take-A-Break_

(Close your shop for a day)

- _Boon_

(Obtain a dividend of 25% on every sells)

- _Boom_

(Obtain a dividend of 50% on every sells)

- _Stockbrocker_

(You may buy Stocks)

- _Roll On_

(Roll again)

- _Arcade_

(Play one of the mini games to win money)

- _Cannon_
(You’re sent to the square of an opponent)


```
All of these space needs :
```
```
An (Empty) Shop Model
```
```
District / Destination Square ID
of 255
```
```
Initial Value & Initial Shop
Payment Price of 65535
```
**_BACKSTREETS_**

#### A B C D E

Next pretty useful space to spice up your maps are the
**_Backstreets_** _,_ five of them are available, **A B C D E** , they are the
teleporters that bring you from a space A to a space B

To decide where the Backstreet teleports your character, fill
the _District /_ **_Destination Square ID_** with the **SQUARE ID** you
aim for.

Your map won't freeze if your **Square ID** Destination is not an
another Backstreet, it can be any sort of space as long as it is in
the game.


#### ONE WAY ALLEY DOOR

#### ONE WAY ALLEY DOOR ONE WAY ALLEY DOOR

#### A B C D

Here their function is slightly different.
One Way Alley Door (Letter) is where you ENTER
One Way Alley Door is where you EXIT.

The **_Entrance_** should always have the Square ID of the
EXIT.

The **_EXIT_** requires the **_District_** to which it is linked.
(e.g : Street 4 Square 32 entrance, Street 6 Square 56 Exit)
(ENTRANCE) (Destination Square ID / District = **56** )
(EXIT) (Destination Square ID / District = **6** )

Despite that, you can have multiple times an Entrance
Door leading to an exit. The only limitation for an **_EXIT_**
is that it can welcome **FOUR** doors at the same time.


I don't know how works the Switch | Lift / Magmalice Start | Magmalice |
Lift End | Unknown 0XE2 as I did not do any map implementing them yet.

(But for sure in a future update I will define how they work and how to
implement them)
The only thing I know for each of those squares is

Switch is present in the map Angel.frb which is the map where portion of
map moves each time you step on the switch

Lift/Magmalice Start is where the lift start in the board with Volcano once
Magmalice switch was pushed. (Golems moving the character from point A
to point B)

Magmalice is the triggering of map modification in the volcano map.

Lift End is surely where the Lift/Magmalice Start is supposed to stop and
force player to leave on a square adjacent to it.

Unknown 0XE2 if I read well is a Chance Card Trigger using specific line
Destination Square ID / District as the number for the card to trigger...

I will return back on those after checking them as all I tell there is only a
hypothesis, explaining the small written size, as it is only useful if you are
interested to give me a hint on those before I do find myself the answer for
each of those case.

I did investigate a few No Looping / Vertical (Super Mario Galaxy) /
Vertical + Horizontal (Glitchy), if you’re interested in those, look at IV, if
you don’t wish your map to scroll, then ignore it.


#### II – POSITION

This part is a bit more mathematical but, I promise I will
try not to get you lost in a math hell.

Your BANK when you create a new map is always
located on the map with COORDINATE

X, 0 and Y, 0

```
X is LONGITUDE
Y is LATITUDE
```
**_Each space has a distance of 64X64 (63 or less explained in IV)_**

To spare you time to always have a side screen open with
table of 64 here is one done fast. All you’ll need is here

#### 64 X 1 = 64 64 X 11 = 704

#### 64 X 2 = 128 64 X 12 = 768

#### 64 X 3 = 192 64 X 13 = 832

#### 64 X 4 = 256 64 X 14 = 896

#### 64 X 5 = 320 64 X 15 = 960

#### 64 X 6 = 384 64 X 16 = 1024

#### 64 X 7 = 448 64 X 17 = 1088

#### 64 X 8 = 512 64 X 18 = 1152

#### 64 X 9 = 576 64 X 19 = 1216

#### 64 X 10 = 640 64 X 20 = 1280


Those are Basic Coordinates for spaces. Here with the
number you will set, X can move or on the RIGHT (+) or
the LEFT (-). The same is to apply to Y, DOWN (+) and
UP (-)

For the beginners, don’t hesitate to keep the BANK on
position [X,0 Y,0] , it will avoid you some boring
calculation by 64 all the time and work as an easy
reminder of where your map starts.


_Add Square_ will add a SQUARE on
location [X,0 Y,0], then it is up to you to move it using X
and Y. (See Figure 1.)

(Figure 1. Add Square)

If you click on Add Square, the new one will be
positioned on X,0 and Y,0 under the next available ID for
the square, in this case ID 35, now you can move it
wherever you want next to an another square, but with
some **_Limitations_** once again

- Keep in mind the rule of 64
- No more than Four Ways should a square be
    linked to, or Waypoints will crash **(Explained in III and IV)**
- **85 SQUARES + will get game to freeze!**
- **District above number 11 won’t work.**
- **3 to 6 Properties/Vacant Plot MAX. per Districts**


**Basic Example. Let’s take a blank map...
(Figure 2. / 3. / 4. / 5.)**

**2. Blank map only having Bank**


**3. Add A Square (SQUARE ID 1)
4. Give Coordinates to this Square (X,64 Y,0)**


**5. Fill up other needed information, here if it is a
property, such as** **_District_** **and** **_Shop Model (District_** **0** **_=_**
**A** **_, Shop Model (180g) Bakery_** **(Automatic generated values)** **_Initial
Value_** **= 180** **_, Initial Shop Payment Price_** **= 29** **_)_**

Now you can repeat the process and place other squares
as to form a map. Next once you have your map, you
have to give it Waypoints.


#### III – WAYPOINTS

(Figure 6. A Map Newly Created)


You have now a fully created map! Good job! But
something is missing, the Waypoints.

They act here as the path you can use.
Autopath is good but won’t be enough if you wish to do
more complex maps (you can check on part IV how to make more complex maps).

The Waypoints are working that way.

The space you did select appears highlighted.

Bank in the figure 6 has an ID of 0 and if you observe
waypoints on figure 7 it works that way. Coming from
space 1 you reach space 3, or coming from space 3 you
reach space 1.


(Figure 7. Waypoints of Square ID 0)

It works that way
**_WAYPOINT 1_**
Entry Square ID = 1 (Where you come from to reach 0)

Destination Square ID = 3 (Where you go if you come
from 1 by space 0)


There your character on Space 0 can go to space 3

If you wish both ways to be possible to use, then
implement a second way point.

#### WAYPOINT 2

Entry Square ID = 3 (Coming from 3 reaching 0)

Destination Square ID = 1 (Going from 0 to reach 1)

There your character on Space 0 can reach space 1,
meaning there with those 2 waypoints, you can now or
go one side, or another.

There you need to apply this system to every space.

Try to apply always Entry Square ID lowest to highest
number each.

**255** here means Path deactivated.

It can be a bit tricky but if this can help, use this schema.

A(Former Space) → B(Current Space) → (Future Space) C
Entry Square ID Square ID Destination Square ID

For pathing you don’t need to link _EXIT Alley Way Door._
Waypoint is not needed between two _Backstreets_ since it’s
_Destination Square ID_ which rules the teleport, not Waypoints.


Also for Waypoint of a _Alley Way Door ENTRANCE_ , think that
Destination Square ID is the one of _Alley Way Door EXIT_!
And, that the Entry Square ID of _Alley Way Door EXIT_ is all the
_ENTRANCE Alley Way Door_ with Destination Square the
Adjacent one with as District / Destination Square ID the
District to which it is linked.


**_IV – FUNNY TRICKS_**

You like funny tricks? You wish to realize funny map like

This?


Or...

This?

Great, then you’re in the right place!

For the first one, you can play easily on the Positioning of your
Squares.

Instead of 64, you can change it, as long as one of the
parameters is 64 away (X or Y) the other one can be between 0
and 64, to create more angular maps like the first one!

Also, you can always make the map a ONE WAY instead of
going BACK and FORTH... By implementing only one
Waypoint, forcing your character to only go Forth all the time
making complex map like the second one!