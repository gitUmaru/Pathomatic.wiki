<p><img width="100%" height="auto" src="https://github.com/gitUmaru/Pathomatic/raw/master/assets/images/InitialLogo.png"></p>

# main.dart

Some quick context about how Flutter works, Flutter is Google’s UI toolkit for building beautiful, natively compiled applications for mobile, web, and desktop from a single codebase. Flutter revolves around the idea of widgets; so much so, that nested and embedded widgets are the cornerstone for developing functioning UI. 

> I heard you like widgets, so I put widgets in your widgets

As such, it makes sense to think of the widgets as nodes on a tree, where nested widgets are nodes attached to other nodes (refer to Figure 1. for visuals). This way we can look at stacked widgets in a sensible manner; later on we look at pages or screens in a similar way.

![](https://miro.medium.com/max/676/1*z_A9htJmE6THrxZeloVRiw.png)

The `class myApp extends StatelessWidget` class inherits from `StatelessWidget` which is a widget that describes part of the user interface by building a constellation of other widgets that describe the user interface more concretely. The building process continues recursively until the description of the user interface is fully concrete.

The `Widget build(BuildContext context) {...}` method is simply the location of the node on the entire graph.