1. Check out the source code

```
$ git clone https://github.com/YOUR_USERNAME/EdgeCloudSim.git
```

2. Create a Java project in Eclipse, and select EdgeCloudSim folder instead of default location

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/eclipse_installation/img1.png)

3. If the simulation config files and the output folder path are not provided via command line orgument, default values are used. Default output folder is EdgeCloudSim/sim_result/ite1. So, create  sim_result/ite1 folders under EdgeCloudSim

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/eclipse_installation/img2.png)

4. Run sample_application/mainApp.java.

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/eclipse_installation/img3.png)

5. The simulation results would be generated under EdgeCloudSim/sim_result/ite1.

![](https://github.com/CagataySonmez/EdgeCloudSim/raw/master/doc/images/wiki/eclipse_installation/img4.png)

6. You can use matlab files to plot your results. First of all, you should adjust the getConfiguration.m file according to your simulation settings, e.g. the output folder path, the number of iteration and scenario names. Please do not invoke plotGenericResult function, it is an helper function so that we don't directly invoke it. plotGenericResult function is invoked with proper arguments in other matlab files; you can see an example usage in the plotAvgFailedTask.m file.