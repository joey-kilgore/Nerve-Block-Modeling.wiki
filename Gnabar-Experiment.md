# Gnabar Experiment  

**NOTE** This data and simulations were based off code from [THIS COMMIT](https://github.com/mrjoeboo123/Nerve-Block-Modeling/commit/ad96cb1ab305cb0fb33935477e7e62cd35c04a15) and since then many updates and bugs have been fixed. The biggest fix was the [asymmetry](https://github.com/mrjoeboo123/Nerve-Block-Modeling/issues/17) fix.
---
The purpose of this experiment is to observe the effects that changing the gnabar value (fast sodium conductance). The initial value as seen in the AXNODE.mod file is 3.0 mho/cm2. This value will vary from 2.7 to 3.3 in increments of 0.15 (ie ±10% with increments of 5%). All changes to gnabar will effect the center nodes. The experiment can be run from the [GnabarMultiThread.py](https://github.com/mrjoeboo123/NEURON/blob/master/Python%20Scripts/GnabarMultiThread.py) file.  
  
## Procedure  
#### GnabarMultiThread.py  
Because NEURON can not have multiple instances of itself within the same process, we use a python script that creates multiple instances of a separate script that will then run NEURON. The GnabarMultiThread.py is the master process, and from it all sub processes (GnabarExperiment.py) are created. When creating a sub process, an argument list is generated so that each process writes its output to a unique file, and it passes the parameters that each process will run. The only parameter being passed is the gnabar value that the process will be observing. In this case 5 processes will be made, and will test values 2.7, 2.85, 3.0, 3.15, and 3.3  
  
#### GnabarExperiment.py  
Each sub process will be testing a specific gnabar value, and it will output to a process specific file. Once the output is set, NEURON is instantiated and multiple hoc commands are passed. The first couple of commands are to set the working directory and load files into NEURON (!NOTE you will need to change the directory path on line 17 to wherever you have the 'Current Simulation' folder!). The actual command to start the simulation for this specific thread is created on line 22, it simply calls the 'changeGnabarFromCenter' proc and passes the gnabar value that the process is testing.   
  
#### Multiple_Simulations.hoc  
This is where the actual simulation takes place. To get to this point, there are already multiple simulations running concurrently testing multiple gnabar values, so this is where varying number of changed nodes will be tested. The procedure being observed is the changeGnabarFromCenter which was called from the GnabarExperiment.py. First the simulation is set with some basic initial parameters. The waveform is set to a 10kHz sine wave with no offset. The pulse train onset is set to 10ms, and the duration is set to 300ms. First all gnabar values are set to 3.0 and the block threshold is found. Then only the center node is changed to the gnabar value passed, and the block threshold is tested again. The rest of the tests increase the number of nodes that are changed. This is done starting with only 2 nodes on each side of the center node, then 4, then 6, and so on all the way till 14 nodes on each side have been changed and tested.  
  
## Results  
The initial results are spread across multiple csv files, (file0.csv, file1.csv, etc). These can be copied into multiple sheets on a single excel file to condense everything into one workbook. Then all the block thresholds can be condensed and the following graph can be created.   
![](https://github.com/mrjoeboo123/NEURON/blob/master/Wiki/Gnabar%20Experiment/Inital%20Data.JPG "Initial Data")  
Based on this data, there were some interesting holes in the data, which were filled in by running additional tests one at a time. The two very easily filled holes occur during the first two changes of gnabar to 2.7. When only the center node is changed and when two nodes on each side are changed the range is insufficient for blocking. By running the tests by hand and increasing the search range to above 600000nA, these two values can be found. In addition to this, simulations were run to collect data when only one node on each side of the center node is changed.  
![](https://github.com/mrjoeboo123/NEURON/blob/master/Wiki/Gnabar%20Experiment/Final%20Data.JPG "Initial Data")  

