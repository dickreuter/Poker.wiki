If you just want to run the bot, please download the binaries from here: https://sourceforge.net/projects/partypoker-pokerstars-pokerbot/

For a start please make sure of the following:

* Use Partypoker standard setup. Currently, the bot only works on tables with 6 people and where the bot is always sat at the bottom right.
* Put the partypoker client (inside the VM) and the bot outside the VM. Put them next to each other so that the bot can see the full table of Partypoker.
* In setup choose Direct Mouse Control. It will then take direct screenshots and move the mouse. If that works, you can try with direct VM control.
* Start with a table like Supersonic2 on Partypoker where the stakes are low
( In the strategy editor create a copy of a Supersonic2 strategy and edit it yourself so that you win.
* The bot may not work with play money as it's optimised on small stakes to read the numbers correctly.

Please contact me on google hangout under dickreuter@gmail.com if you want to contribute to the project. Here a few suggestions of what you could do: [Open projects](https://github.com/dickreuter/Poker/projects) 

If you want the python version, install 64 bit anaconda3 from here: https://www.continuum.io/downloads
Then create a virtual environment with the environment.yml file that is included in this git repo:
`conda env create -f environment.yml -n poker_venv`

Install tesseract binaries and add them to the path from here: https://github.com/UB-Mannheim/tesseract/wiki

The current version is compatible with Windows. Make sure that you don't use any dpi scaling, Otherwise the tables won't be recognized. 

It is important you put the Poker software in a virtual machine otherwise your account will get blocked. You can download virtualbox for free. Install Windows in it and then download the PartyPoker or PokerStars software in it. Run the bot outside of this virtual machine. As it works with image recognition make sure to not obstruct the view to the Poker software.


> ***tip :*** If the software cannot read the virtual machine because you unluckily resized your pokerstar table window,
Here is a beautiful [background](https://github.com/dickreuter/Poker/raw/master/wiki/VM_background_1280_720.png?raw=True) you can set as your virtual machine background, all you have to do then is to resize the VM screen to [1280,720], move the poker table window over the footprint, start the pokerbot