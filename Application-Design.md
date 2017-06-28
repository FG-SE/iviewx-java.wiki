When building an application with IView X Java, you have
three different options of integrating eyetracking into
your application.

![IView X Architecture][1]

## Receiver ##

Using bare receivers is the right choice, if your application
needs one-off eyetracking data samples, or if your application
is running in a main loop that allows you to fetch eyetracking
data every frame.

This setup will mostly be found in video games, or interactive
programs that run a similar main loop. You can get a new data
sample every iteration of the loop, do time based operations
(like looking at an object for more than one second), or control
an object in the game world using the users gaze as an input.

This approach is mostly unusable for normal GUI applications.
All popular GUI frameworks run the application in a single
thread, so you would freeze the User Interface using a loop
like the one below. The only way to circumvent this fact is
to run the eyetracking process concurrently to the GUI
thread. Before implementing this yourself, check out the
[Recorder](#recorder) and [Reactive Stream](#reactive-stream)
functionalities provided by the IView X Java library.

### Example ###

```java
IViewX.connectLocal();
ETReceiver<ETSample> receiver = IViewX.getSampleReceiver();

while(running) {
    ETResponse<ETSample> response = receiver.getNext();

    switch(response.getType()) {
        case NO_NEW_DATA_AVAILABLE:
            useOldInformation();
            break;
        case NEW_DATA:
            useNewInformation();
            break;
        case SOURCE_DEPLETED:
            handleSourceEmpty();
            break;
    }

    calculateNewState();
    render();
}

IViewX.disconnect();
```

## Recorder ##

Using a recorder is the right choice, if you simply want to capture
eyetracking data for a certain amount of time, without freezing your
User Interface.

This setup will usually be used for applications that present a static
stimulus to the user. The recorder will capture the eyetracking information
for a certain time, for example by using a start/stop button.
The recorded data can then be post-processed and analyzed in terms of the
stimulus that was presented.

This approach doesn't perform too well on stimuli that are dynamically
changed, as you will have to track every change of the stimulus, to
accurately post-process and analyze.

### Example ###

```java
ETRecorder<ETEvent> recorder = new ETRecorder<>(IViewX.getEventReceiver());

startButton.onClick(e -> recorder.start());
stopButton.onClick(e -> recorder.stop());

gui.showStimulus();

processButton.onClick(e -> {
    ETChronologicCollection<ETEvent> events = recorder.getRecordedData();
    performAnalysis(events);
    gui.displayAnalysisResults();
});
```

## Reactive Stream ##

Using a reactive stream is the most powerful of the three alternatives,
but also the most complicated as you will have to use [RxJava][2] to
work with the stream. You can think of a reactive stream as an Observable that
holds a collection, which you can subscribe to. In this manner you can
chain together operations that process the eyetracking data samples
published on the stream.

RxJava hosts its own [Wiki][3], which should give you a good understanding
of what reactive programming is, and what it is used for. While it is a
long read, the time will be well invested. You will learn how to operate
on a stream, how to schedule certain computations to run on different
threads for boosting performance, and how to handle backpressure (a situation
in where the eyetracker produces more data than you can process in real-time).

There is also a project called [RxJavaFx][4], which allows you to feed
your computed results back into a JavaFx application.

## The GUI application dilemma ##

As you might have already guessed, adding eyetracking support to a
GUI application is hard. Very hard.

This is a hard problem, because
programmers want to map the eyetracking data to the element on the
user interface that the user currently gazes at. While fetching this
information is possible, using GUI framework features like
`Platform.runLater()`, the frameworks are not giving you any guarantees
on these operations. In the worst case, your application will flood the
*runLater*-queue and your user interface will freeze.

What programmers usually do instead, is play around that problem,
by using a per-frame rendered user interface (as in the receiver example
above), or presenting a static stimulus (as in the recorder example above),
or reducing the frequency at which *runLater*-calls are invoked while making
sure, that no completely accurate data is expected, as instantanuous
scheduling is usually not guaranteed.

How you approach your application design is very dependent on the
kind of domain you are targeting. Make sure to think your design
through very well, identify alternatives and workarounds and pay
attention to non-functional requirements, such as performance guarantees.

---

**Next:** [[Examples]]

[1]: images/architecture.png
[2]: https://github.com/ReactiveX/RxJava
[3]: https://github.com/ReactiveX/RxJava/wiki
[4]: https://github.com/ReactiveX/RxJavaFX