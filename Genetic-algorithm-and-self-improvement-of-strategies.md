
After a number of hands (usually 250 or more) the genetic algorithm analyses the stacked barplot below. 
The below charts show 4 stages: pre-flop, flop, turn and river. Each stage has two bars: $wins and $losses. 
When it finds that calling or betting is too aggressive for certain stages, the parameters for the curve that is used to decide whether to fold, call or bet, are adjusted in strategies.xml (through minimum required equity and the curvature). For example we can see that the call winnings at the turn are slightly less than the call losses, which means the bot should probably be slightly less aggressive at that stage, even more so at the River where all calls appear to end up in losses. On the other hand, bets appear to work very well, they could potentially be even more aggressive.

![](http://www.dickreuter.com/poker_charts.png)

Can can manually run the genetic algorithm and see what recommendations it would make. When you press ok it will be saved and a new strategy will start. Alternatively you can cancel. In the XML file each strategy has a definition after how many hands automatically a new strategy will be created, if the loss exceeds a certain amount.

![](https://github.com/dickreuter/Poker/blob/master/wiki/genetic_algorithm.jpg?raw=true)

