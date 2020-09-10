<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# camera_helper.dart
**This is the current camera workflow being used**, since I switched over to using image classification instead of image detection. This echos the same architecture of `back_end/camera.dart` but spread over two files (`camera_helper.dart` and `tflite_helper.dart`). 

This file initializes the camera and the the `tflite_helper.dart` infers results.

# tflite_helper.dart
This file classifies and outputs the image classification results back to the `detect_screen.dart` file. Refer to that file for how the model outputs are formatted as well. For the model to run it must be inputted as a bytesList which we do via the image frame.

We also use native Flutter support to sort the inferences from most confident to least confident.

[Original repo for classification code](https://github.com/umair13adil/tensorflow_lite_flutter)