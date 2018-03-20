1. Check out the source code

```
$ git clone https://github.com/YOUR_USERNAME/EdgeCloudSim.git
```

2. Open your terminal and change working directory to EdgeCloudSim/scripts/sample_application

3. Compile the source code

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/terminal_installation/img1.png)


4. Run the default scenario. If you don't provide proper arguments, the simulation processes will not started! Please check the help message in case of a failure

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/terminal_installation/img2.png)

5. The console output of the simulation processes can be found under output/\<date\>/default_config/iten.log

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/terminal_installation/img3.png)

6. The simulation results would be extracted and generated under EdgeCloudSim/scripts/sample_application/output/\<date\>/default_config/ folder

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/terminal_installation/img4.png)

7. You can use the matlab files to plot your results. First of all, you should adjust the getConfiguration.m file according to your simulation settings, e.g. the output folder path, the number of iteration and scenario names. Please do not invoke plotGenericResult function; it is an helper function so that we don't directly invoke it. plotGenericResult function is invoked with proper arguments in other matlab files; you can see an example usage in the plotAvgFailedTask.m file.


note: If you want to stop the simulation processes, you should use 'killall java' command successively until all the java processes are killed