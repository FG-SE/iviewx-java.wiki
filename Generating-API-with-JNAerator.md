If you need to regenerate the JNA binding to the
`IViewXAPI.dll`, you can do this by using the
[JNAerator][1] tool.

We generated the bindings like this:

```bash
java -jar .\jnaerator-0.13-SNAPSHOT-shaded.jar -mode Directory -runtime JNA -noLibBundle 'C:\Program Files (x86)\SMI\iView X SDK\include\iViewXAPI.h' 'C:\Program Files (x86)\SMI\iView X SDK\bin\iViewXAPI.dll'
```

This creates a directory called `iviewxapi`, that
contains all of the JNA bindings and no bundled
library file. You will then have to copy the whole
folder into the IView X Java project and make sure,
that the `IViewXAPILibrary.java` file correctly
loads, if the `IViewXApi.dll` is in the users
`PATH` environment variable.

As you can see, we used the 0.13-SNAPSHOT-shaded of
JNAerator for the initial generation. As this
is a small open source project, there are no
guarantees for maintenance and updated documentation.
If you only need to make small changes due to
a new version of the IView X SDK, it might be
easier to modify the existing JNA bindings than
to completely regenerate everything.

[1]: https://github.com/nativelibs4java/JNAerator