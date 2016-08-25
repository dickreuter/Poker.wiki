## Welcome to Nicolas Dickreuter's Python Pokerbot

This pokerbot plays automatically on Pokerstars and Partypoker. It works with image recognition, montecarlo simulation and a basic genetic algorithm. The mouse is moved automatically and the bot can play for hours. Captchas in Partypoker are sent to deathbycaptcha which has somebody resolve them usually within 15 seconds.

![](http://www.dickreuter.com/poker_fullscreen.png)


### The genetic algorithm
![](http://www.dickreuter.com/poker_charts.png)
After a number of hands (usually 250 or more) the genetic algorithm analyses the stacked barplot below. 
The below charts show 4 stages: pre-flop, flop, turn and river. Each stage has two bars: $wins and $losses. 
When it finds that calling or betting is too aggressive for certain stages, the parameters for the curve that is used to decide whether to fold, call or bet, are adjusted in strategies.xml (through minimum required equity and the curvature). For example we can see that the call winnings at the turn are slightly less than the call losses, which means the bot should probably be slightly less aggressive at that stage, even more so at the River where all calls appear to end up in losses. On the other hand, bets appear to work very well, they could potentially be even more aggressive.
