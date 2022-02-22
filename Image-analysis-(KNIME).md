## Setting up KNIME
[KNIME](https://www.knime.com/) is open source, available for free and can be downloaded [here](https://www.knime.com/downloads). It is a modular data analysis tool that allows users to build software workflows through a graphical user interface and is therefore useful for image analysis projects that involve a lot of images (i.e. comparable to [CellProfiler](https://cellprofiler.org/)). <br/><br/>

After installing KNIME, you'll have to change your .ini file to increase RAM space, which we need for tracking. [Here](https://www.knime.com/faq#q4_2) you can find instructions  how to do this. 


## Install FFMPEG
For video downsampling inside KNIME you'll need to install [ffmpeg](https://www.ffmpeg.org/).<br/> 

## Download the KNIME workflow
The workflow can be downloaded [here](https://github.com/Fritze/WormObserver/blob/master/code/KNIME/WormObserver.knwf).
<br/>

We also provide [an additional workflow](https://github.com/Fritze/WormObserver/blob/master/code/KNIME/WormObserver_training_new.knwf) that you can use for training machine learning models to classify segmented bitmasks (e.g. omega turns).
<br/>


## Open the WormObserver workflow in KNIME

You'll also need to install KNIME extensions for the workflow to run correctly. <br/> If you open the workflow for the first time, KNIME will automatically ask you to install the missing extensions. <br/> You'll need to install the following: _"Image processing", "Vernalis KNIME nodes", "KNIME external tool support"_<br/><br/>

You'll also need to activate the **ImageJ macro** and the **FMI toolbox**. <br/>
<br/> Please go to: <br/> ```File > Preferences > Install/Update > Available Software Sites``` and tick the box for ```"KNIME Community Extensions (Experimental)"```.
<br/> To activate the FMI KNIME toolbox click on ```Add``` and enter ```https://community.knime.org/download/ch.fmi.knime.plugins.update``` under ```location```. Then click on ```Apply and Close```.
<br/> Then go back to ```Help > Install New Software...``` under ```Work with``` select  ```KNIME Community Extensions (Experimental)``` and check the box for ```KNIME Community Extensions - Image Processing and Analysis``. Click on ```Next>``` at the bottom of the window and proceed with the installation. You'll need to restart KNIME. <br/>

Next, go again to ```Help > Install New Software...``` under ```Work with``` and select the FMI site and check the box for ```Uncategorized``` and proceed with the installation as before. Now you'll have all necessary components ready and the workflow shouldn't throw any errors. <br/>


## Configure the workflow
Generally, the workflow can be used either *while* the acquisition of a timelapse is still ongoing or *after* all movies have been acquired. <br/> These two modes each require a slightly different workflow set-up: <br/><br/>
If you want to run the workflow in parallel to the aquisition, chose the grey start and end workflows and connect those to the middle part (by connecting the nodes marked in purple to the nodes marked in blue). <br/>
If your acquisition is done or you want to re-analyze a dataset, connect the light blue workflows to the middle part.
<br/><br/>
Some nodes will require configuration prior to running the workflow on your computer.<br/>
These nodes are marked in red. 

4 nodes will require your input (from left to right):
* **Java Edit Variable (1)**: Here you'll have to define the framerate (fps) of your incoming videos and also define the fps rate you want to downsample to.
* **Table Creator**: The IDs of the timelapses you want to analyze (usually named by their data *YYYY-MM-DD_HH_MM_SS*)
* **Java Edit Variable (2)**: The path to the timelapse data. 
* **

