<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>


# bndbox.dart
### Please note that this file is not being used in the current version of Pathomatic due to versioning conflicts of various APIs

This file is mainly supposed to be used with the TFLite Flutter plugin. TFLite does onboard object detection and inferences and the output of those inferences are: `detectedClass`, `confidenceInClass`, and `rect` (coordinates of the box).

The output looks something like this:
```dart
{
  detectedClass: "tumour",
  confidenceInClass: 0.69,
  rect: {
    x: 0.31,
    y: 0.41,
    w: 0.59,
    h: 0.26
  }
```
`x, y, w, h` are between [0, 1]. You can scale `x, w` by the width and `y, h` by the height of the image.

The methods described in this file simply compute and draw widgets on the screen with coloured borders for you to use. It also has a method for PoseNet as well if you wish to only highlight key points instead of boxes.


# camera.dart
### Please note that this file is not being used in the current version of Pathomatic due to versioning conflicts of various APIs.
### Also note that this dart file heavily relies on the home.dart file as well.

This file simply initializes the camera controller and the TFLite models. It then displays the inferences on top of the camera using various widgets. This is very similiar to camera_screen.dart in terms of camera capability and functionality. The difference lies in initState() method.

# constants.dart
We needed a few static constants for selecting the ML models, but this is **no longer being used**.

# globals.dart
We defined a few global variables, mainly for the text controller so that we can pull the info and update it from any page. This is generally bad practice and should be avoided. However, in our case this seemed to work best in lieu of passing around parameters or using static constants.

# route_generator.dart
This file is crucial for the maintenance and general work flow of the application. This file works as a FIFO stack where you can add and pop stacks. Each page is treated as a stack and every time you redirect the user to a certain route or page, you add another stack to the pile.

Some of these routes use a parameter before you can call a stack, however for most cases the parameter can be an arbitrary String. Additionally, the homepage route is not currently being used since object detection is not yet implemented.

# ./image_stitching/

This folder follows the same `build()` and `init()` design conventions as the other dart files. This entire page is meant to be for the user to request a digital copy of their slide based on the images that they have taken. I have done this through a button that prompts an email with a JSON object attached.

