<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# main.dart

Some quick context about how Flutter works, Flutter is Google’s UI toolkit for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase. Flutter revolves around the idea of widgets; so much so, that nested and embedded widgets are the cornerstone for developing functioning UI. 

> I heard you like widgets, so I put widgets in your widgets

As such, it makes sense to think of the widgets as nodes on a tree, where nested widgets are nodes attached to other nodes (refer to Figure 1. for visuals). This way one can look at stacked widgets in a sensible manner; later on one looks at pages or screens in a similar way.

<p><img width="75%" height="auto" src="https://itome.team/blog/2019/12/flutter-advent-calendar-day6/build_context_of_text.png"></p>

**Figure 5.** Tree representation of Flutter widget stack

### main()
This instantiates the initial application. It has been wrapped in a Phoenix function so that we can restart the app for a new patient.

### MyApp()
The `class myApp extends StatelessWidget` class inherits from `StatelessWidget` which is a widget that describes part of the user interface by building a constellation of other widgets that describe the user interface more concretely. The building process continues recursively until the description of the user interface is fully concrete.

The `Widget build(BuildContext context) {...}` method is simply the location of the node on the tree. We need to return a Widget, for main it is simply a MaterialApp()

The `precacheImage(AssetImage(...))` loads the image early and allows for smoother UX.

Lastly, the `MaterialApp()` returns a widget, it is basically a template for what Flutter thinks you want the page to look like. It wrap a few widgets for you and displays them on screen. 

It does take a few parameters like debugShowCheckedModeBanner, title, and home which just initialize the app with some basic context. The most notable ones are: home, initialRoute, and onGenerateRoute.

#### home
This key word parameter, in our context, takes in the class that generates the page. For us, we have used `WelcomePage()`.
#### initialRoute
This key parameter guides the method to which "route" we want Pathomatic to go to. Routes in Flutter are simple pages that we want to go to. One caveat about routes is that they act like stacks using the First In First Out (FIFO), this means that in order to go back a page you have to pop the stack.
#### onGenerateRoute
This keyword parameter takes an instantiated RouterGenerator Obeject

# camera_screen.dart

This is where the camera screen lives, there is another page called camera but this is for viewing, taking, and leading to the uploading page of the camera.

### CamerScreen()
This class simply inherits from StatefulWidget and builds the actual the camera page that the user will interact with.

### _CameraScreenState()
The camera screen defines a few instance fields, the two x and y Position fields define the location of the cross hair. selectedChoice3 and imagePath are strings that define ML model choice and the image path of the picture taken respectively. Lastly, the controller and selectedCameraIdx are instance fields that initialize the camera.

#### initState()
This method scans for all available cameras and then initializes the camera surface through a CameraController, this way you can take pictures.

#### build()
This builds all the front end using various stack of widgets. Read through the Flutter documentation for most of this.
#### _captureControlRowWidget()
This builds most of the bottom bar including the take picture icon and magnification button in the bottom left. This method also leads to the take picture method which generates a random file name and saves the image in cache. The icon also will lead to the proper previewScreen.
#### _choiceAction3(), _mlTextWiget(),_onCapturedPressed(), and other
These three methods and others simply add some functionality to the overall app. Many of these methods are commented and documented in the actual file themselves.

# preview_screen.dart

### PreviewImageScreen()
This class simply inherits from StatefulWidget and builds the actual the preview page that the user will interact with.

### build()
This builds all the front end using various stack of widgets. Read through the Flutter documentation for most of this.

**Most of the code is documented in their respective files, please open issue if there is something left ambiguous.**

**[Flutter Documentation](https://flutter.dev/docs)**