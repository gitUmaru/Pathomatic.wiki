<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# detect_screen.dart

This is the page where the user sees everything, the first thing we do is initialize the camera controller with the help of out CameraHelper file we made earlier. As well as a loading animation until the model can properly make inferences.

For the most part the initState() is commented well and makes more sense to view that.

The build widget is just as standard as the other widgets we made for each page. The bottom portion of the app, the detection bar, is built in another method called `_buildResultsWidget`. But this is identical to any other build widget that has been made in the past.

<img src="https://github.com/gitUmaru/Pathomatic/blob/master/README_images/detect.PNG?raw=true" width=75% />

**Figure 6. Screenshot of image detection page from application

[Original repo for classification code](https://github.com/umair13adil/tensorflow_lite_flutter)