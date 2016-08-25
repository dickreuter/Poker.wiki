The following files are relevant:
* **main.py**: Main file to start the pokerbot
* **decisionmaker1.py**: Contains the decision making logic
* **strategies.xml**: Contains parameters for strategies that are used in the decision making logic
* **gui_qt_logic.py**: Management of the GUI
* **curvefitting.py:** Helps to fit curves when two points and a curvature are given.
* **genetic_algorithm1.py:** Genetic algorithm to self-improve parameters for decision making, stored in strategies.xml
* **log_manager.py:** Managing the logging system
* **montecarlo_v3.py:** Native Python version of montecarlo simulation to calculate winning probabilities
* **montecarlo_v4.py:** Pure matrix Numpy version of the montecarlo simulation to get winning probabilities of given hands (currently under construction)
