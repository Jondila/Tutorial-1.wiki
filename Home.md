#**STOCHASTIC SPATIAL SIR MODEL**#

In this tutorial we will demonstrate the use of MASTER by using it to generate simulation history under the stochastic spatial SIR model for infectious diseases. Through the outputs from MASTER we will demonstrate the use of R to visualize the simulated model from MASTER. Apart from that, the model will be used to parameterize QRIOUS data to justify the outputs from the simulations. We will demonstrate how to:

1. develop a spatial SIR model (each S, I and R compartment having an associated RTO). 
2. use the QRIOUS data to parameterize the spatial transition potential rates.

The Susceptible individuals are the one who are at high risk of being infected, Infected individuals are the one who are yet having the pathogen or virus and the Recovered or Removed individuals who are yet recovered from the disease or died of. Symbolically, Susceptible individuals are in **S** compartment, Infected individuals are in **I** compartment and Recovered/Removed individuals are in **R** compartment. The transmission potential from area _**i**_ to area _**j**_ is direct proportional to the amount of time that an individual living in area _**i**_ spend near individuals in area _**j**_ over a specified time interval. Likewise, the transmission potential from area _**j**_ to  area _**i**_ is proportional to the amount of time individuals living in area _**j**_ spend near individuals living in area _**i**_.  


##**MODEL FORMULATION**##


When formulating the stochastic spatial SIR model, there are two underlying assumptions. For the infection to occur the individuals in the population are observed to have changed their location at a given time interval. The population is characterized by Susceptible and Infected individuals move around. The following are the assumptions that are used for the formulation of the spatial SIR model. The assumptions signify a movement between both susceptible population and infected population in different areas within the area of study. The following are the assumptions to formulate the equations of reaction for the spatial SIR model.  

1. An infected individual from area _**i**_ can spend time in area _**j**_ and cause infections in area _**j**_. Likewise an individual from area _**j**_ spends time in area _**i**_ and cause infections in area _**j**_ at a certain transmission rate call &beta;<sub>ij</sub> or &beta;<sub>ji</sub>
2. Individuals in area _**i**_  and _**j**_ can spend all the time in their areas of residence and cause infections at a certain transmission rate call &beta;<sub>ii</sub> or &beta;<sub>jj</sub>

From assumption 1, we can formulate the first reaction by considering a model involving a number of distinct areas each of which is subject to the movement of infected individuals in different areas. We will choose only one equation resulted from this assumption because the two equations are symmetric.


*I<sub>i</sub>+S<sub>j</sub>&rarr;I<sub>i</sub>+I<sub>j</sub>* 

*I<sub>j</sub>+S<sub>i</sub>&rarr;I<sub>j</sub>+I<sub>i</sub>*



From assumption 2, We can formulate the second reaction of the model by considering that the infected individuals remain in their home areas and cause infections to the susceptible population. We will also choose only one equation from this assumption because the two equations are symmetric.

*I<sub>i</sub>+S<sub>i</sub>&rarr;2I<sub>i</sub>*

*I<sub>j</sub>+S<sub>j</sub>&rarr;2I<sub>j</sub>*

From the two sets of equations, we choose one reaction from each assumption because, each set has identical equations and the only difference in them is observed at the place where the reaction begins to take place. Generally the spatial SIR  model will bear the two reactions as written here below;

*I<sub>i</sub>+S<sub>j</sub>&rarr;I<sub>i</sub>+I<sub>j</sub>*

*I<sub>i</sub>+S<sub>i</sub>&rarr;2I<sub>i</sub>*

Note that the reactants S and I are subject to the location **i** and **j** irrespectively. The first reaction equation shows that a reaction can start from an infected individual in area **i** and end up in area **j**. The second reaction equation shows that a reaction starts in area **i** or **j** and ends up in the area where it started.
We will use MASTER to simulate this model and R statistical software package to visualize the output for the spatial SIR model. 

##**SIMULATION**##

We will describe the model and other information required to generate the simulated population size history by using a text file editor and run the input through MASTER. The steps to establish and manipulate MASTER are well explained through in Tim Vaughan's github. To view the tutorial please click the link https://github.com/tgvaughan/MASTER/wiki/Tutorial-1.
Having a thorough grasp of the tutorial above, we initiate the reaction with 1000 number of trajectories and the time for simulation being 100. We dictated to view the output file named with .json extension which will be saved in the BEAST working directory called nz.json. The following are the codes to generate the output file which can be read through R.

##**OUTPUT VISUALIZATION OF SIMULATED DATA USING R**##

Loading the output file into R requires the use of rjson package which is available from CRAN. We use the same commands for installing rjson package following the tutorial referenced in simulation section . For R users, this is the normal way whenever any package is required to perform a certain task within R platform. Thereafter, a set of steps proceeds for the rjson to be downloaded and  installed in R. Following the tutorial We use the **library(rjson)** command to ensure that rjson is downloaded, installed and loaded to within R and is read to perform the required tasks meant for. Loading the output MASTER file in **R** depends on the drive where MASTER is operating through. There are several ways on how to load the file into R platform. We define a variable which stores the output from MASTER. In this tutorial we have used the same codes as in the tutorial of reference and a function within R called **fromJSON** to load the output MASTER. Once the variable is loaded without any problem we can identify the data variable names by the use of a  **names** function.



##**OUTPUT VISUALIZATION FOR REAL DATA USING R**##

QRIOUS - the company that sells anonymized mobile phone data.

The matrix contains the average fraction of total time that individuals in location A spend in location B for all A and B in the available locations.
The locations themselves are "Regional Tourism Organisations" or RTOs.

An initial short-term goal might be to try to develop a spatial SIR model (each S, I and R compartment having an associated RTO) and using the QRIOUS data to parameterize the spatial transition rates.

1.  READING THE CSV FILE IN R


2.  CREATING AN XML FILE IN R


3.  USING MASTER TO GET THE OUTPUT FILE


4.  VISUALIZATION OF THE OUTPUT FILE IN R





    











 
 

 


   