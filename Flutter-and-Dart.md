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

**[Flutter Documentation](https://flutter.dev/docs)**