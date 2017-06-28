Besides the IView X Java repository, we set up
a separate **[Examples Repository][10]**. This
repository contains small code examples,
showcasing how to write your own data types and
receivers, working with the core library and
setting up your eyetracking application using
the iviewx library.

We recommend studying the different examples,
to get a feeling for how the different parts
of the library interconnect.

## Core library examples ##

* [Creating your own chronologic data type][1]
* [Creating your own receiver][2]
* [Using a receiver to fetch data from a source][3]
* [Using a playback receiver to play back data][4]
* [Using a recorder to asynchronously record data from a receiver][5]
* [Minimalistic example of reactive streams and RxJava][6]

## IViewX examples ##
* [Working with the IViewX sample receiver][7]
* [Working with the IViewX event receiver][8]
* [JSON serialization of IViewX data types][9]

[1]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/GazePoint.java
[2]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/GazeReceiver.java
[3]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/ReceiverApp.java
[4]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/PlaybackReceiverApp.java
[5]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/RecorderApp.java
[6]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/StreamServiceApp.java
[7]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/IViewXSampleApp.java
[8]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/IViewXEventApp.java
[9]: https://github.com/FG-SE/iviewx-java-examples/blob/master/src/main/java/Serialization.java
[10]: https://github.com/FG-SE/iviewx-java-examples