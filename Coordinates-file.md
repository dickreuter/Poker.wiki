## screen_scraping
* **get_other_player_pots**: Start with the player after the bot and move clockwise forward
* **get_other_player_status**: Start with the player after the bot and move clockwise forward
* **get_dealer_position**: This one goes counter clockwise and starts with 3 players before the bot, which is the player that is the dealer when the bot is UTG. The second entry is the dealer position when the bot is UTG+1

## mouse_mover
The mouse mover describes where the mouse needs to move to when action is taken. Please note that it is randomized. The system works as follows:
\[1,0,419,493,100,35\]
means
<source>[repetition, delay in secs, x1,y1,width,height]</source>

Each mouse action can have several buttons, for example bet plus means it fist presses the plus button several times and then goes on to press raise.

* **BetPlus**:\[\[3, 0.3, 673, 465, 30, 10\],\[1,0, 675, 492, 100, 31\]\]. This means, press the plus button 3 times (with the top left coordinates of the button, and then how wide and high the button is for the randomization, wait for 0.3 seconds and then move on to press the raise button once.
* **Bet Bluff**: This will be the same as the raise button (bet)
* **Call2**: All in call button, is where usually the raise button is in pokerstars

## edit or fix the coordinates

In case of a poker software update, the elements positions would move on screen, you can help the scraper to find accurate image elements bounds:

**Before taking screenshots of virtual machine, be sure to [setup the poker software](https://github.com/dickreuter/Poker/wiki/Setup-instructions) correctly**

#### 1) Extract the coordinates to SVG files

- go to table folder

```sh
cd /Poker/poker/tables
```

- take a screenshot of your VM with the poker software inside (you can find some in your poker/log/screenshots folder), the shot needs its [top left corner](https://github.com/dickreuter/Poker/blob/master/poker/pics/PS/topleft.png?raw=true) to be guessable by the scraper (ie the poker bot logs " - table - DEBUG - Top left corner found"))

- save it to ```/Poker/poker/tables/backgrounds/{TABLE_NAME}.png``` where TABLE_NAME depends on the table you want to edit (PS2, PS, SN, PP)

- Transform the `coordinates.json` into svg files :

```sh
python 1-create_svg_from_coordinates.py
```

#### 2) edit the coordinates

- edit the coordinates file(s) created in `/Poker/poker/tables/templates/*.svg` with [inkscape](https://inkscape.org/fr/release/)

- You can then move and scale the element groups of the svg files with inkscape, it doesn't matter if the text is also scaled. If you delete a foreground element to edit the ones behind, it won't delete the element in `coordinates.json` file, it's coordinates just won't be updated.
>You may want to change the image in background in order to visualize all the elements. Hit `Edit -> xml editor` in inkscape. In the xml view, click on the group with `id="background"`, edit the `xlink:href` value and set it to your background image path.
 
#### 3) test the scraper results

```sh
python 2-scrapingTester.py
```
- If the zones extracted by the scraper are incorrect, move the stuff again in the .svg files


#### 4) Save the edited coordinates back to the `coordinates.json` file

```sh
python 3-save_svg_back_to_coordinates.py
```