<img src="../images/FreeSkiBanner.png"
	alt="Free Ski Banner"
	style="display: block; margin: 0 auto"/>
	
<img src="../images/FreeSki.png"
	alt="Free Ski"
	style="display: block; margin: 0 auto"/>
	
We're given a Free Ski executable that was compiled with python, and a couple of hints how to extract and decompile it using [PyInstaller Extractor](https://github.com/extremecoders-re/pyinstxtractor) and [Decompyle++](https://github.com/zrax/pycdc). 

First extract the .pyc files

<img src="../images/FreeSkiXtractor.png"
	alt="Free Ski Xtractor"
	style="display: block; margin: 0 auto"/>
	
Then, instead of decompyle++, I used use [pylingual](https://www.pylingual.io) to convert from .pyc back into the original python.

I created an img and font folder with some image and font files to be able to run the program.  Just for accuracy I used these [sprites](https://www.spriters-resource.com/pc_computer/skifree/asset/26925/) so I could better see what was happening in the game.

In the Mountain, which begins at approximately line 186, there is a function GetTreasureLocations (approximagely line 234).  It takes a random seed based on the Mountain's name, and conducts a series of caluclations to create a dictionary of treasure locations.  I first took the randomness out of this funciton and placed the treasures ten feet below each other at the center of the map where the skiier begins. This allowed me to easily collect the treasures and achieve the win condintion.

<img src="../images/FreeSkiTreasuresSetPoint.png"
	alt="Free Known Point Treasures"
	style="display: block; margin: 0 auto"/>

However, the flag was not properly decrypted:

<img src="../images/FreeSkiWinGarbledFlag.png"
	alt="Win Garbled Flag"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>  

There is another function called SetFlag at approximately line 306.  

<img src="../images/FreeSkiSetFlag.png"
	alt="Set Flag Function"
	style="display: block; margin: 0 auto"/>

This sets a random seed from a series of calculations based on each treasure's value, then decodes the mountain's encoded flag based on XORing a random int for each letter in the flag.

The SetFlag is called with a list of treasures collected at approximately line 380. The treasure value is set at line 377

<img src="../images/FreeSkiSetTreasureValue.png"
	alt="Set Treasure Value"
	style="display: block; margin: 0 auto"/>

and is based on the first value in the collided row (the vertical location), the mountain width, and the offset in the collided row (horizontal location).

Because the treasure locations are dependent on the mountian name, and the set flag decoder is dependent on the treasure location, these seemingly random seeds will always be the same.  We can then calculate the treasure location and the flag decoder values, bypass the game play, and print the flag.

On approximately line 390, collisions are checked to see if the collision item is a treasure.  If so, it appends the vertical location of the treasure times the mountain width plus the horizontal location of the treasure.  If we simply append these predictable values to the treasures_collected list, the decoding seed will be set appropriately and the flag will be displayed.

Here is the augmented win function:

```
def win():
    screen.fill(pygame.Color('white'))
    pygame.display.flip()

    mnt = Mountains[0]  # not sure why, but only Mt. Snow works
    skier = Skier(screen_width / 2, skier_vertical_pixel_location)
    skier.elevation = mnt.height - skier_start
    obstacles = ObstacleSet(mnt, mnt.height - skier_start, obstacle_draw_distance)
    reset_mode = False
    treasures_collected = []
    for key in mnt.treasures.keys():
        treasures_collected.append(key * mountain_width + mnt.treasures[key])
    SetFlag(mnt, treasures_collected)
    screen.blit(victoryimage, (42, 42))
    x = screen_width / 2 - flag_text_surface.get_width() / 2
    y = screen_height / 2 - flag_text_surface.get_height() / 2 + 40
    screen.blit(flag_text_surface, (x, y))
    pygame.display.flip()
    input()

if __name__ == '__main__':
    win()
#    main()
```


<img src="../images/FreeSkiWin.png"
	alt="Free Ski Win"
	style="display: block; margin: 0 auto;
	width: 85%; height: auto"/>

<h4 style="text-align: left;"><a href="OnTheWire.md" style="text-decoration: none; color: red"</a><< On the Wire</h4><h4 style="text-align: right;"><a href="SnowblindAmbush.md" style="text-decoration: none; color: green"</a>Snow Blind Ambush >></h4>