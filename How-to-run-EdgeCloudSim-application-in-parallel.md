In order to run multiple scenarios in parallel, we provide a shell script for Linux based systems.
Here you need to know 3 important points:

1. _**EdgeCloudSim/scripts/sample_application/run_scenarios.sh:**_

   You can provide the number of parallel processes and the number of iterations for your simulation by using this script.
At the end of each iteration, simulation results would be compressed in the ite_n.tgz files.
To run your sample application, you need to modify java command in runner.sh script in a way to declare the java class which includes your main method.
Please note that the number of parallel processes should be decided by considering the memory consumption of your simulation application and the number of cores of your computer.

2. **_EdgeCloudSim/scripts/sample_application/simulation.list:_**

   You can declare multiple simulation scenarios in this file.
Each line should contain simulation settings files which are required by EdgeCloudSim.
For example:

   `1hour_config;edge_devices.xml;applications.xml`  
   `2hour_config;edge_devices.xml;applications.xml`  
   `3hour_config;edge_devices.xml;applications.xml`

3. **_EdgeCloudSim simulation settings files:_**

   Following files are required by EdgeCloudSim for different purposes:
 * _EdgeCloudSim/scripts/sample_application/config/config.properties_: stores common settings
 * _EdgeCloudSim/scripts/sample_application/config/applications.xml_: stores application characteristics
 * _EdgeCloudSim/scripts/sample_application/config/edge_devices.xml_: stores edge devices architecture (topology)