The following instructions will get you up and running with the
**iviewx-java** library.

### Prerequisites ###

* Java 1.8 or higher
* IView X SDK 4.2 or higher
* IView X Eyetracking Server
* The SDK `/bin` folder in your PATH environment variable

**Note:** The library has been tested with the SMI Red-m Eye Tracker
          and the IView X SDK 4.2. Other models and SDK versions might
          fail to run, or need a few tweaks to the SDK adapter. See the
          developer section of the User Guide for further information.

### Installation ###

If you are using a build tool, you can add **iviewx-java** as a
dependency.

#### Gradle: ####

```groovy
compile 'de.unihannover.se.iviewxjava:iviewx-java:x.y.z'
```

#### Maven: ####

```xml
<dependency>
  <groupId>de.unihannover.se.iviewxjava</groupId>
  <artifactId>iviewx-java</artifactId>
  <version>x.y.z</version>
  <type>pom</type>
</dependency>
```

All versions of the library, as well as the  above snippets with
the most recent version inserted, can be found on the projects
[Bintray package site][1].

The library is hosted on JCenter, so make sure to add it as a
repository in your build configuration.

#### Building from Source: ####

If you do not use a build tool, you can also build the project from
source.

Simply clone this repository and run one of the *archives*
Gradle tasks to produce a JAR file, which you can add to
your project.

```bash
# Produces a JAR without the dependencies
gradlew.bat jar

# Produces a fat JAR, containing all of the dependencies
gradlew.bat fatJar
```

**Note:** The use of a build tool for dependency management is advised

## Running the Tests ##

To run the tests for the **iviewx-java** library, clone this repository
and call the *test* Gradle task.

```bash
gradlew.bat test
```

The **iviewx-java** repository is integrated with Travis CI, to
identify failing builds early on.

---

**Next:** [[Overview]]

[1]: https://bintray.com/fg-se/iviewx-java/iviewx-java