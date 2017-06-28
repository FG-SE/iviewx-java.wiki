The **iviewx-java** library is a Java adapter for the SMI IView X SDK.

The library consists of two parts:

The **[iviewx-java/core][1]** library contains classes and interfaces
that allow the fetching and stabilization of chronologically ordered data
from sources that provide a conforming receiver. The core library
also offers services for asynchronous data recording and integration
with **[RxJava][2]**.

The **[iviewx-java/iviewx][3]** library contains the adapter to the SMI
IView X SDK, the receivers and data types to integrate with the core
library, and serialization functionality for storing or transmitting
eyetracking data.

We will look into these library parts in more depth in the next sections.

---

**Next:** [[Core]]

[1]: https://github.com/FG-SE/iviewx-java/tree/master/src/main/java/de/unihannover/se/iviewxjava/core
[2]: https://github.com/ReactiveX/RxJava
[3]: https://github.com/FG-SE/iviewx-java/tree/master/src/main/java/de/unihannover/se/iviewxjava/iviewx