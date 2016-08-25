
### The decision making process
The decision is made by the Decision class in decisionmaker1.py. A variety of factors are taken into consideration:
* Equity (winning probability), which is calculated by Montecarlo_v3.py (will be replaced with a faster numpy-only version in Montecarlo_v4.py)
* Equity and minimum call/bet value need to be on the left of the corresponding curve in order for the bot not to fold
* Various other factors, such as behaviour in the previous round are taken into consideration

![](https://www.dropbox.com/s/zru6jily8elxwqw/strategy_analyser1.jpg?raw=1)

![](https://www.dropbox.com/s/ol0bdsdp0c9d8cq/strategy_analyser_scatter.jpg?raw=1)