**STOCHASTIC SPATIAL SIR MODEL**

In this tutorial we will demonstrate the use of MASTER by using it to generate simulation history under the stochastic spatial SIR model for infectious diseases. Through the outputs from MASTER we will demonstrate the use of R to visualize the simulated model from MASTER. Apart from that, the model will be used to parameterize QRIOUS data to justify the outputs from the simulations. We will demonstrate how to:

1. develop a spatial SIR model (each S, I and R compartment having an associated RTO). 
2. use the QRIOUS data to parameterize the spatial transition potential rates.

The transmission potential from area "i" to area "j" is direct proportional to the amount of time that an individual living in area "i" spend near individuals in area "j" over a specified time interval. Likewise, the transmission potential from area "j" to  area "i" is proportional to the amount of time individuals living in area "j" spend near individuals living in area "i".  


**MODEL FORMULATION**
When formulating the stochastic spatial SIR model, there are two underlying assumptions. The assumptions assumes the  change in the number of location where the Susceptible and Infected individuals move around.

1.    