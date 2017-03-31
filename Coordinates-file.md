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