If you just want to run the bot, please download the binaries from here: https://sourceforge.net/projects/partypoker-pokerstars-pokerbot/

For a start please make sure of the following:

* Use Partypoker standard setup. Currently, the bot only works on tables with 6 people and where the bot is always sat at the bottom right.
* Put the partypoker client (inside the VM) and the bot outside the VM. Put them next to each other so that the bot can see the full table of Partypoker.
* In setup choose Direct Mouse Control. It will then take direct screenshots and move the mouse. If that works, you can try with direct VM control.
* Start with a table like Supersonic2 on Partypoker where the stakes are low
( In the strategy editor create a copy of a Supersonic2 strategy and edit it yourself so that you win.
* The bot may not work with play money as it's optimised on small stakes to read the numbers correctly.

Please contact me on google hangout under dickreuter@gmail.com if you want to contribute to the project. Here a few suggestions of what you could do: [Open projects](https://github.com/dickreuter/Poker/projects) 

If you want the python version, install anaconda from here: https://www.continuum.io/downloads
Both 32bit and 64bit Python 3.5 will work, but if you run the bot in a virtual machine, you may need to use a 32bit anaconda. If you just run the poker software in a virtual machine, you can take the 64bit. But then you can't use your computer while the bot plays as it will move your mouse around (unless you use the new vbox interface, which directly accesses the mouse in the vbox).

The current version is compatible with Windows but it should mostly also run on a mac (you're welcome to try and improve).

Required libraries are:
* OpenCV, you may have to manually install it in downloading http://www.lfd.uci.edu/~gohlke/pythonlibs/#opencv and then pip install filename
* PIL (for screenshots)
* Pyhook from http://www.lfd.uci.edu/~gohlke/pythonlibs/
* lmfit (for curve fitting)
* Tesseract:  https://github.com/tesseract-ocr/tesseract/wiki or for Windows https://github.com/tesseract-ocr/tesseract/wiki/Downloads. Make sure to add tesseract to your windows environment path variable
* Pytesseract (wrapper for tesseract)
* pymongo (to store the data)
* pyvbox

It is important you put the Poker software in a virtual machine otherwise your account will get blocked. You can download virtualbox for free. Install Windows in it and then download the PartyPoker or PokerStars software in it. Run the bot outside of this virtual machine. As it works with image recognition make sure to not obstruct the view to the Poker software.