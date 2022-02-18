## Setting up KNIME
[KNIME](https://www.knime.com/) is open source, available for free and can be downloaded [here](https://www.knime.com/downloads).
After installing knime, you'll have to change your .ini file to increase RAM space, which we need for tracking. [Here](https://www.knime.com/faq#q4_2) you can find instructions  how to do this. 
<br/>
<br/>
You'll also need to install KNIME extensions. In KNIME go to ```Update > Install new software```.
<br/>
<br/>
You need to install the following packages: _"Image processing", "Vernalis KNIME nodes", "KNIME external tool support"_<br/><br/>
Please also activate the ImageJ macro. This is a bit more tedious, please bear with me: <br/> ```Under > parameters > Install/update > Available software sites``` enable ```"Community contributions"```. <br/> Then go back to ```install new software > KNIME Community Contributions-Image Processing & Analysis.```<br/>

## Open the WormObserver workflow in KNIME
The workflow can be downloaded [here](https://github.com/Fritze/WormObserver/blob/master/code/KNIME/WormObserver.knwf).
<br/>
<br/>
We also provide [an additional workflow](https://github.com/Fritze/WormObserver/blob/master/code/KNIME/WormObserver_training_new.knwf) that you can use for training machine learning models to classify segmented bitmasks (e.g. omega turns).

## Install FFMPEG
For video downsampling inside KNIME you'll need to install [ffmpeg](https://www.ffmpeg.org/).<br/>
Once installed, change the filepath that points to the ffmpeg installation within the KNIME workflow.
<br/>
<br/>
You'll also need to change the random forest node to point towards the right model that can be downloaded here. 
 