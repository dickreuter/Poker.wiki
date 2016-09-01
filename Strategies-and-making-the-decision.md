
### The decision making process
The decision is made by the Decision class in decisionmaker1.py. A variety of factors are taken into consideration:
* Equity (winning probability), which is calculated by Montecarlo_v3.py (will be replaced with a faster numpy-only version in Montecarlo_v4.py)
* Equity and minimum call/bet value need to be on the left of the corresponding curve in order for the bot not to fold
* Various other factors, such as behaviour in the previous round are taken into consideration

![](https://github.com/dickreuter/Poker/blob/master/wiki/strategy_analyser1.jpg?raw=True)

![](https://github.com/dickreuter/Poker/blob/master/wiki/strategy_analyser_scatter.jpg?raw=True)