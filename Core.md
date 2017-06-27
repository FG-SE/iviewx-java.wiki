The **core** library provides all the classes and interfaces for
working with chronologic data from various sources.

The building blocks of the core library are:

* [Chronologic Data](#chronologic-data)
* [Receivers](#receivers)
* [Advanced Receivers](#advanced-receivers)

## Chronologic Data ##

**Chronologic Data** is data that can be compared in terms of their
temporal acquisition. This is usually done by providing a timestamp
for your data. If you want to implement your own chronologic data
type, you have to implement the **[ChronologicComparable][1]**
interface.

### Example ###

```java
public class MyData implements ChronologicComparable<MyData> {
    private int timestamp;

    public MyData(int timestamp) {
        this.timestamp = timestamp;
    }

    public int getTimestamp() {
        return timestamp;
    }

    @Override
    public int chrCompareTo(MyData other) {
        return Integer.compare(timestamp, other.getTimestamp();
    }
}
```

Usually you will not have to implement chronologic data types
on your own, as IView X Java provides you with the
[Data Types](#data-types) used by the IView X SDK. But if
you want to use your own data with the core library, this
will be your entry point.

Since chronologic data usually has to be processed in bulk,
the core library also offers a [ETChronologicCollection][2],
which guarantees the correct chronological order of added
elements. This collection supports most of the operations
usually found in Java collections.

## Receivers ##

**Receivers** are the work horses, pulling data from a source,
and converting it into chronologic data for further use.
Receivers also provide the low-level access for
[Advanced Receivers](#advanced-receivers).

To implement your own receiver, you have to extend the
**[ETReceiver][3]** abstract class.

Receivers provide their response in a functional way, wrapping
the returned value in a [ETResponse][4]. This allows the
programmer to check for edge cases using a simple switch/case
statement.

Receivers also provide build-in support for data stabilization,
using the strategy pattern. The documentation for the
[ETStabilizationStrategy][5] interface provides more information
on how to create a custom stabilization strategy. If no stabilization
strategy is supplied, no stabilization will be performed by default.

### Example ###

```java
public class MyDataReceiver extends ETReceiver<MyData> {
    private DataSource mySource;

    public MyDataReceiver(DataSource source, ETStabilizationStrategy<MyData> strategy) {
        super(strategy);
        this.mySource = source;
    }

    @Override
    protected ETResponse<MyData> getNextFromSource() {
        if(mySource.isDepleted()) {
            return new ETResponse<MyData>(ETResponseType.SOURCE_DEPLETED, null);
        }
        else if(mySource.hasNewData()) {
            return new ETResponse<MyData>(ETResponseType.NEW_DATA, convertToMyData(mySource.getNext()));
        }
        else {
            return new ETResponse<MyData>(ETResponseType.NO_NEW_DATA_AVAILABLE, null);
        }
    }

    private MyData convertToMyData(MySourceData sourceData) {
        return new MyData(sourceData.getTimestamp());
    }
}
```

Usually you will not have to implement a receiver
on your own, as IView X Java provides you with the
[Receivers](iviewx.md#receivers) used by the IView X SDK.
But if you want to use your own data with the core library,
you will have to provide a receiver that returns your
chronologic data type.

Since you will often have to *play back* chronologic
data (for example in your tests, or for analyzing previously
recorded data), IView X Java ships with a [ETPlaybackReceiver][6]
that accepts a [ETChronologicCollection][2] and returns
every element in chronologic order. This makes it easy to
swap out a receiver for a real source, like an eyetracker,
for a mocked implementation that simply *plays back* data.

## Advanced Receivers ##

The **Advanced Receivers** build on a normal receiver and
extend its functionality. There are two advanced receivers
that are included in IView X Java. A **[Recorder](#recorder)**
for asynchronous data recording and a **[Reactive Stream](reactive-stream)**
that acts as a bridge to the [RxJava][7] library.

### Recorder ###

The **[ETRecorder][8]** class provides a easy way to asynchronously
record data retrieved from a normal receiver.

#### Example ####

```java
ETRecorder<MyData> myRecorder = new ETRecorder<>(myDataReceiver);

// Start recording with a pollrate of 50ms (20Hz)
myRecorder.startRecording(50);

doSomeOtherWork();

// Stop the recording and retrieve the recorded data
myRecorder.stopRecording();
ETChronologicCollection<MyData> myDataCollection = myRecorder.getRecordedData();
```

### Reactive Stream ###

The **[ETStreamService][9]** class provides a bridge to the
[RxJava][7] library. Data is fetched asynchronously and can
be processes by the functions provided by [RxJava][7].

There will be no detailed description on how to work with
the reactive stream in this guide, as [RxJava][7] hosts
a extensive [Wiki][10] that covers all you need to know.
Make sure you read up on backpressure and scheduling, as
these are essential in realtime eyetracking applications.

Please note that IView X Java provides a [RxJava 2.x][7] stream.

#### Example ####

```java
ETStreamService<MyData> myStreamService = new ETStreamService<>(myDataReceiver);

// Get stream from the stream service
Flowable<MyData> myStream = myStreamService.getStream();
myStream.someRxJavaOperations();

// Start the stream service (the service only publishes data on the stream while running)
myStreamService.start();

doSomeOtherWork();

// Stops the stream service and publishes the onComplete notification on the stream
myStreamService.shutdown();
```

## Where to go next? ##

Additional information on when to use the different receiver
types can be found on the [Application Design][Application_Design.md]
page.

In the [Examples][11] folder in the IView X Java repository
you can find small projects that show, how to create your own
chronologic data types, how to create custom receivers, how
to use the different receiver types and more.

---

**Next:** [[IViewX]]

[1]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/chronologic/ChronologicComparable.html
[2]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/chronologic/ETChronologicCollection.html
[3]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/receiver/ETReceiver.html
[4]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/receiver/response/ETResponse.html
[5]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/receiver/stabilization/ETStabilizationStrategy.html
[6]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/receiver/ETPlaybackReceiver.html
[7]: https://github.com/ReactiveX/RxJava
[8]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/recorder/ETRecorder.html
[9]: https://fg-se.github.io/iviewx-java/javadoc/de/unihannover/se/iviewxjava/core/reactive/ETStreamService.html
[10]: https://github.com/ReactiveX/RxJava/wiki
[11]: TODO