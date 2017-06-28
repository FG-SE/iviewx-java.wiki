The **iviewx** library provides all the classes and services for
connecting to the IView Eyetracking Server, calibrating the
eyetracker, as well as all
the data types and receivers needed to connect the eyetracker to
the core library functionality. For transmitting, or storing
eyetracking data, we also provide JSON (de-)serialization for
the main data types used by the IView X SDK.

The building blocks of the iviewx library are:

* [IViewX Services](#iviewx-services)
* [Data Types](#data-types)
* [Receivers](#receivers)
* [Serialization](#serialization)
* [Exceptions](#exceptions)

## IViewX Services ##

The **[IViewX][1]** class is your main-entry-point for working with
a SMI Eyetracker. This library communicates with the eyetracker through
the IView Eyetracking Server.

![IViewX - Layers][2]

If your Eyetracking Server is running and your connection information
is correctly set up, you can connect your application like this:

```java
// Explicit IP-Adresses for sender and receiver
IViewX.connect("127.0.0.1", 4444, "127.0.0.1", 5555);

// Autofills local connection information for Red-m devices
IViewX.connectLocal();
```

If you look through the documentation of the IViewX class, you will see,
that all services are provided as static methods. We made this design
decision to ensure, that only one connection at a time can be opened
from a Java application. As you will see, this also decreases the amount
of boilerplate code needed for your eyetracking setup.

The next thing you want to do is calibrate your eyetracker for more
accurate gaze to screen coordinate mapping:

```java
IViewX.calibrate();
```

This will pop-up a calibration windows, managed by the IViewX SDK.
Note that you might have to start calibration inside that window
using the `SPACE` key.

The IViewX class also contains a bunch of other methods to configure
the eyetracker, get status reports, disconnect from the server, etc.
For a full feature list, check out the [IViewX documentation][1].

## Data Types ##

The IView X SDK uses two main **Data Types**, samples and events, which
are implemented in IView X Java in the two classes **[ETSample][3]**
and **[ETEvent][4]**.

### Samples ###

Samples contain eyetracking data, at a single point in time, for the
left and right eye. The eyetracking data for a single eye is saved in
an [ETEyeData][5] object.

This information contains:

* Pupil diameter [mm]
* Horizontal position of the eye relative to the camera [mm]
* Vertical position of the eye relative to the camera [mm]
* Distance of the eye to the camera [mm]
* Horizontal gaze position on the screen [px]
* Vertical gaze position on the screen [px]

### Events ###

Events contain eyetracking data for the most recent fixation event.
A fixation event occurs, if the user looks at a small region for more
than a fixed amount of time (amount not specified in the IView X
documentation, usually a fraction of a second). Events are usually used
when non-fixation data is not relevant.

Events contain the following information:

* Start timestamp [us]
* End timestamp [us]
* Which eye [[ETEye][6]]
* Horizontal fixation position on the screen [px]
* Vertical fixation position on the screen [px]

## Receivers ##

The [IViewX][1] class encapsulates the **Receivers** for receiving
eyetracking data from a SMI Eyetracker in a Singleton fashion. This
ensures, that there can only be one receiver of the same kind in the
application at a time.

You can get the receivers like this:

```java
ETReceiver<ETSample> sampleReceiver = IViewX.getSampleReceiver();

ETReceiver<ETEvent> eventReceiver = IViewX.getEventReceiver();
```

If you want to add a stabilization strategy to the receiver, you can
assign one after getting the receiver. Note that this changes the
stabilization strategy for all other references to this receiver
as well.

```java
sampleReceiver.setStabilizationStrategy(myStabilizationStrategy);
```

## Serialization ##

IView X Java ships with JSON **serialization** and **deserialization**
support for the [ETSample][3] and [ETEvent][4] classes. You can find
the serialization services and additional documentation on how to use
them in the [json serialization package][7].

## Exceptions ##

All parts of the iviewx library can throw runtime exceptions. The
[documentation][8] lists the possible exceptions for every method.
For an overview of all exceptions, see the [exception package][9].

---

**Next:** [[Application Design]]

[1]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/IViewX.html
[2]: images/iviewx-layers.png
[3]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/data/ETSample.html
[4]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/data/ETEvent.html
[5]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/data/ETEyeData.html
[6]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/data/ETEye.html
[7]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/iviewx/serialization/json/package-summary.html
[8]: https://fg-se.github.io/iviewx-java/javadoc/overview-summary.html
[9]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/exception/package-summary.html