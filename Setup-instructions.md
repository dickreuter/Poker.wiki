If you just want to run the bot, please download the binaries from here: https://sourceforge.net/projects/partypoker-pokerstars-pokerbot/

For a start please make sure of the following:

* Use Partypoker standard setup. Currently, the bot only works on tables with 6 people and where the bot is always sat at the bottom right.
* Put the partypoker client (inside the VM) and the bot outside the VM. Put them next to each other so that the bot can see the full table of Partypoker.
* In setup choose Direct Mouse Control. It will then take direct screenshots and move the mouse. If that works, you can try with direct VM control.
* Start with a table like Fast Forward Holdem $1-$2 on Partypoker where the stakes are low
( In the strategy editor create a copy of a strategy and edit it yourself so that you win.
* The bot may not work with play money as it's optimized on small stakes to read the numbers correctly.

The current version is compatible with Windows. Make sure that you don't use any dpi scaling, Otherwise the tables won't be recognized. 

It is important you put the Poker software in a virtual machine otherwise your account will get blocked. You can download virtualbox for free. Install Windows in it and then download the PartyPoker or PokerStars software in it. Run the bot outside of this virtual machine. As it works with image recognition make sure to not obstruct the view to the Poker software.