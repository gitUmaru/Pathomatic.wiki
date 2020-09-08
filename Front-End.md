<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# dashboard.dart
This page takes some `String key` as a parameter. typically this is a global var for the user's name. The whole page is a series of widgets stylized in a certain way. There a few helper methods at the bottom that are for alerts and processing the cameras.

For the most part, the most functional parts of this file are the ones that contain the `onPressed: () {...}` parameter for redirecting, adding, and popping stacks on the route generator.

I highly recommend using a Flutter cookbook for front end and just copying and pasting some of those snippets. All the content on here is aesthetic.

# home.dart
### Please note that this file is not being used in the current version of Pathomatic due to versioning conflicts of various APIs
This is where most of the object detection information gets initialized and redirected to camera.dart. The user simply selects a button and the back end functionality works like so.

|onSelect(model)|
|---------------|
|loadModel()|
|TFlite.loadModel()|
|load model and labels|
|goto camera.dart|

# info.dart
This file contains the user registration and validation portion of the app.  
