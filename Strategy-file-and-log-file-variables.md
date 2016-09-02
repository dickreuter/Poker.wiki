The strategies.xml file contains the parameters for the strategies. The current strategy is listed on top under  <CurrentStrategy>...</CurrentStrategy>

Below that there are all past strategies that have been used. The genetic algorithm will copy the last one and make small improvement to it in copying the values to a new one.
* PreFlopCallPower: Curvature of preflop call limit 
* FlopCallPower: 
* TurnCallPower
* RiverCallPower 

* PreFlopMinCallEquity: Starting point of the curve for preflop
* FlopMinCallEquity
* TurnMinCallEquity
* RiverMinCallEquity


* PreFlopBetPower: Same for betting
* FlopBetPower 
* TurnBetPower 
* RiverBetPower 

* PreFlopMinBetEquity: Starting point of the curve for betting preflop
* PreFlopMaxBetEquity updated="False">0.80</PreFlopMaxBetEquity>
* FlopMinBetEquity updated="False">0.65</FlopMinBetEquity>
* FlopCheckDeceptionMinEquity updated="False">0.85</FlopCheckDeceptionMinEquity>
* TurnMinBetEquity updated="False">0.6</TurnMinBetEquity>
* RiverMinBetEquity updated="False">0.66</RiverMinBetEquity>


* CoveredPlayersCallLikelihoodPreFlop 
* CoveredPlayersCallLikelihoodFlop


        <FlopBluffMinEquity updated="False">0.3</FlopBluffMinEquity>
        <FlopBluff updated="False">0</FlopBluff>
        <TurnBluffMinEquity updated="False">0.25</TurnBluffMinEquity>
        <TurnBluff updated="False">1</TurnBluff>
        <RiverBluffMinEquity updated="False">0.60</RiverBluffMinEquity>
        <RiverBluff updated="False">1</RiverBluff>


        <BetPlusInc updated="False">2</BetPlusInc>

        <alwaysCallEquity updated="False">0.985</alwaysCallEquity>
        <betPotRiverEquity updated="False">0.97</betPotRiverEquity>
        <betPotRiverEquityMaxBBM updated="False">9</betPotRiverEquityMaxBBM>

        <secondRiverBetPotMinEquity updated="False">0.99</secondRiverBetPotMinEquity>

        <secondRoundAdjustmentPreFlop updated="False">0.03</secondRoundAdjustmentPreFlop>
        <secondRoundAdjustment updated="False">0.1</secondRoundAdjustment>
        <secondRoundAdjustmentPowerIncrease updated="False">2</secondRoundAdjustmentPowerIncrease>

        <potAdjustmentPreFlop updated="False">1</potAdjustmentPreFlop>
        <maxPotAdjustmentPreFlop updated="False">0.1</maxPotAdjustmentPreFlop>

        <potAdjustment updated="False">1</potAdjustment>
        <maxPotAdjustment updated="False">0.1</maxPotAdjustment>

        <smallBlind updated="False">0.02</smallBlind>
        <bigBlind updated="False">0.04</bigBlind>
        <initialFunds updated="False">2.0</initialFunds>

        <bullyDivider updated="False">5</bullyDivider>
        <minBullyEquity updated="False">0.50</minBullyEquity>
        <maxBullyEquity updated="False">0.75</maxBullyEquity>

        <pokerSite updated="False">PP</pokerSite>

        <c updated="False">0.4</c>

        <strategyIterationGames updated="False">500</strategyIterationGames>
        <considerLastGames updated="False">500</considerLastGames>
        <minimumLossForIteration updated="False">-3</minimumLossForIteration>