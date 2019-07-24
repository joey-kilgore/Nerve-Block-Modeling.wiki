# Why  
Improve the model's prediction at kHz frequencies. The original MRG model was not directly validated for high frequency stimulation. There has been evidence to show dielectric dispersion in axon membranes dating back to 1974 ([Takashima and Schwan, 1974](https://link.springer.com/content/pdf/10.1007%2FBF01870172.pdf)). Including this phenomenon will improve the reliability for modeling this type of stimulation.    

# How  
The implementation is directly from the work of [Howell, Medina, and Grill](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4582421/). The actual code for this can be found in the freq_dep_capacitance.hoc file. Using NEURON's [LinearMechanism](https://www.neuron.yale.edu/neuron/static/new_doc/modelspec/programmatic/linmod.html), the equations derived are implemented and applied to all compartments in the model. Using the insert_cf() proc, all LinearMechanisms are created and added to the model.  
#### ***Warning* that currently there is no way to remove this once added. Also, the fiber diameter should not be changed after this is added.**     

# Recreating Results  
To ensure the implementation within this code base was working, tests were conducted to try and replicate the results in the original work ([Howell, Medina, and Grill](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4582421/)). The two tests recreated were the block threshold test, and the conduction velocity test (see figures 5b and 6b Myelinated respectively).  
### Conduction Velocity  
The conduction velocity is simple to find and only requires running a single simulation of each diameter, so no multi-threading was needed to collect the data in a relatively short period of time. The [conductionVelocity()](https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Current%20Simulation/Multiple_Simulations.hoc) proc was improved to include a second test which was used to calculate the velocity from one node to the next, and then average across nodes 20 to 80. The output is given in the form 'node number,time AP reached node' and then the average velocity is printed.  
<p align="center">
<img src="https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Wiki/Frequency-Dependent%20Graphs/ConductionVelocityOriginal.PNG" width="300"/>
<img src="https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Wiki/Frequency-Dependent%20Graphs/ConductionVelocity.PNG" width="300"/>
</p>   

(Left) Original Image from "Effects of Frequency-Dependent Membrane Capacitance on Neural Excitability" [Howell, Medina, and Grill](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4582421/)  
(Right) Recreated after implementation within this code base  
### Block Threshold  
The block threshold tests are much more computationally expensive. To improve the speed, python scripts were written to spread the workload onto multiple threads. Using the master sub-process structure outlined in the [python scripts README.md](https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Python%20Scripts/README.md) the [ThresholdMultiThread.py](https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Python%20Scripts/TresholdMutliThread.py) and [ThesholdExperiment.py](https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Python%20Scripts/ThresholdExperiment.py) function as the master and sub-process respectively. These sub-processes then call on the [findThreshold()](https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Current%20Simulation/ThreshFinder.hoc) proc. The search bounds for the 10um and 15um diameter fiber can be kept at the same value for most frequencies, but the 5.7um diam required using a linear interpolation of a few points, and then creating the bounds based on that. Doing this allowed for testing a smaller range (increasing efficiency).  
<p align="center">
<img src="https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Wiki/Frequency-Dependent%20Graphs/BlockThresholdOriginal.PNG" width="300"/>
<img src="https://github.com/joey-kilgore/Nerve-Block-Modeling/blob/master/Wiki/Frequency-Dependent%20Graphs/BlockThreshold.PNG" width="400"/>
</p>  

(Left) Original Image from "Effects of Frequency-Dependent Membrane Capacitance on Neural Excitability" [Howell, Medina, and Grill](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4582421/)  
(Right) Recreated after implementation within this code base*  

*Note that the amplitudes of the recreated graph are half that of the original values. This is because in the code the amplitude is set by the peak value, while the original work shows the peak-to-peak value. Instead of converting, this was left to give a closer representation to the actual settings of the simulation.