# Tomcat + SLF4J + Logback

[![Java CI](https://github.com/tomcat-slf4j-logback/tomcat9-slf4j-logback/workflows/Java%20CI/badge.svg)](https://github.com/tomcat-slf4j-logback/tomcat9-slf4j-logback/actions?query=workflow%3A%22Java+CI%22)
[![Documentation](https://img.shields.io/badge/Documentation-Available-blue)](https://tomcat-slf4j-logback.github.io/tomcat9-slf4j-logback/)
[![Eclipse](https://img.shields.io/badge/license-Eclipse-blue.svg)](https://www.eclipse.org/legal/epl-v20.html)
[![Project Stats](https://www.openhub.net/p/tomcat-slf4j-logback/widgets/project_thin_badge.gif)](https://www.openhub.net/p/tomcat-slf4j-logback)
[![Maven central](https://maven-badges.herokuapp.com/maven-central/com.github.tomcat-slf4j-logback/tomcat9-slf4j-logback/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.tomcat-slf4j-logback/tomcat9-slf4j-logback)


Tomcat SLF4J Logback is a drop-in replacement for Tomcat JULI, allowing Tomcat's internal logging to use SLF4J and Logback. Logback Access is provided for convenience only.


## Quick Start

If you want to quickly configure Tomcat to use SLF4J and Logback, download the latest ZIP package from

- [Tomcat 9](https://central.sonatype.com/artifact/com.github.tomcat-slf4j-logback/tomcat9-slf4j-logback)

and extract it into `$CATALINA_HOME`.

**Be advised:** This will replace `server.xml` with the packaged default configuration, including the logging valve.

The following directions are for manual setup.

After downloading, copy the files as follows:

* `bin/tomcat-juli.jar` to `$CATALINA_HOME/bin` (replacing existing `tomcat-juli.jar`)
* `bin/setenv.sh` or `bin\setenv.bat` to `$CATALINA_HOME/bin` (this script contains proper variable name
and doesn't require any changes, unless you have your own version of `setenv.sh`/`setenv.bat` script)
* `conf/logback.xml` to `$CATALINA_HOME/conf`
* `conf/logback-access.xml` to `$CATALINA_HOME/conf`
* `conf/server.xml` to `$CATALINA_HOME/conf` (this file contains proper valve and doesn't require any
changes, unless you have your own version of `server.xml`)
* `lib/logback-core-*.jar` to `$CATALINA_HOME/lib`
* `lib/logback-access-*.jar` to `$CATALINA_HOME/lib`

Delete `$CATALINA_HOME/conf/logging.properties`. This will turn off `java.util.logging` completely.

If you use your own `setenv.sh` in `$CATALINA_BASE/bin`, the default one `$CATALINA_HOME/bin/setenv.sh` will not be used,
so you have to define `juli-logback.configurationFile` Java property in your local `setenv.sh` manually. 
You can define it to use default configuration file like in `bin/setenv.sh` or to use any other located on your filesystem, 
just make sure that Tomcat process will have enough privileges to read it.

`conf/logback.xml` tries to reflect original Tomcat logging configuration. Feel free to change it.

When using your own preconfigured `server.xml`, the following will need applied.

Add the following `Valve` to `$CATALINA_HOME/conf/server.xml` to enable Logback Access logging:

    <Valve className="ch.qos.logback.access.tomcat.LogbackValve" quiet="true" />

by replacing the original Tomcat JULI `Valve`:

    <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
        prefix="localhost_access_log." suffix=".txt"
        pattern="%h %l %u %t &quot;%r&quot; %s %b" />

Final step: run `$CATALINA_HOME/bin/startup.sh` (or `startup.bat`). Voila!

## Maven Central Distribution

Official distributions are published to Maven Central.  Below are tomcat-juli jars.

To use the Maven artifact, add the dependency for your Tomcat version:

```xml
<dependency>
    <groupId>com.github.tomcat-slf4j-logback</groupId>
    <artifactId>tomcat9-slf4j-logback</artifactId>
    <version>${tomcat.version}</version>
</dependency>
```

When using the Maven JAR distribution, rename the downloaded JAR to `tomcat-juli.jar` before placing it in `$CATALINA_HOME/bin`.
The ZIP package already includes the JAR under that name.

## Java Support

- Java 11 through 27 is supported.
- Logback Access does not support newer logback and therefore remains on 1.3.x release path.

## Details

This project allows Apache Tomcat to use SLF4J and Logback without requiring Commons Logging, Log4j,
or java.util.logging.

This project's main and only goal is to allow the following:

* redirect all `org.apache.commons.logging` (repackaged to `org.apache.juli.logging`) calls to `org.slf4j`
  (repackaged to `org.apache.juli.logging.org.slf4j`) - i.e. handle internal Tomcat logging with slf4j and
  logback binding,
* make still possible to use logback-access with `logback-access.xml` config - using standard functionality
  of logback-access,
* make possible to use independent configuration of slf4j+logback from all web applications which may carry
  their own slf4j-api, logback-core, and logback-classic in their `WEB-INF/lib` directory.
* make possible to use [`logstash-logback-encoder`](https://github.com/logfellow/logstash-logback-encoder)
  for logging in JSON format.

Using only Maven's `pom.xml` file, proper source JARs are downloaded from maven repository and unpacked.
Then all classes are refactored under `org.apache.juli.logging` package/subpackages and then compiled.

To allow web applications to use their own slf4j-api and logback-classic, classes used by Tomcat (particularly
commons-logging) must go into different, non-standard packages. According to 
[Tomcat Documentation](https://tomcat.apache.org/tomcat-9.0-doc/class-loader-howto.html#Class_Loader_Definitions)
web application looks up classes in their `WEB-INF/classes` directory and `WEB-INF/lib/*.jar` files before looking
them in `$CATALINA_HOME/lib`, but **after** looking them in _system class loader_. So Tomcat needs only to
have `tomcat-juli` replaced with versions of `commons-logging`, `slf4j-api`, `logback-core`, and `logback-classic`
refactored into different packages.

Finally, in order to keep the classpath clean, I've chosen the method of selecting Logback's configuration file
using `juli-logback.configurationFile` system property. It is renamed in source files during _refactoring_
phase. Leaving standard `logback.configurationFile` property would cause selecting this file in all web
applications despite of having dedicated, classpath-based `logback.xml` configuration files.

There are four JARs involved in the process transformed into `org.apache.juli.logging` exactly the same way
as commons-logging is transformed in Tomcat's build process. It is eventually compiled into `tomcat-juli.jar`
 - `tomcat-juli` is mandatory, because it is directly referenced during Tomcat's startup process while
   constructing _system class loader_. This JAR is transformed and placed in
   `$CATALINA_HOME/bin/tomcat-juli.jar` file.:

* `commons-logging` - commons logging JAR.
* `slf4j-api` - main SLF4J JAR.
* `logback-core` - core Logback JAR.
* `logback-classic` - actual SLF4J binding JAR.

## Installation

Building the project requires Maven - everything will be downloaded upon build.

Type:

    mvn clean install

Tomcat version for 9 build requires jdk 11.

And move tomcat-juli JAR for your Tomcat version from `target` directory to `$CATALINA_HOME/bin` directory.

More detailed instruction:

1. edit file `pom.xml` to update tomcat/slf4j/logback dependencies
2. run `mvn clean install` to build jar, javadoc, and source
3. run `mvn site` to generate site page
4. move `tomcat-juli.jar` from `target` directory to `$CATALINA_HOME/bin`.

After changing versions (e.g. for Tomcat), run `mvn clean install`.

Running Tomcat now will use default (very verbose) configuration of Logback. To change Logback's
configuration, run Tomcat with the following system variable (using your favorite method of setting such
variables - in `catalina.sh`, `setenv.sh` or other):

The `file:` prefix is optional. Both forms work with the Tomcat startup scripts on Windows and Unix-like systems.
Omitting the prefix also avoids issues when using Git Bash.

    -Djuli-logback.configurationFile=<logback.xml location>

## Configuration

Now you can configure whatever logging technology you want for your web applications. I recommend SLF4J
and Logback because from now on, it will not collide with Tomcat's logging configuration.

While configuring Tomcat's logging, keep in mind that you have to use renamed packages in `logback.xml`
config file, e.g.:

    <configuration>
        <appender name="CONSOLE" class="org.apache.juli.logging.ch.qos.logback.core.ConsoleAppender">
            <encoder>
                <pattern>%d{HH:mm:ss.SSS} %-5level {%thread} [%logger{20}] : %msg%n</pattern>
            </encoder>
        </appender>
        <root level="INFO">
            <appender-ref ref="CONSOLE" />
        </root>
    </configuration>

Alternatively, you can use bundled Logstash encoder for logging in JSON format:

    <configuration>
        <appender name="CONSOLE" class="org.apache.juli.logging.ch.qos.logback.core.ConsoleAppender">
            <encoder class="org.apache.juli.logging.net.logstash.logback.encoder.LogstashEncoder" />
        </appender>
        <root level="INFO">
            <appender-ref ref="CONSOLE" />
        </root>
    </configuration>

Configuration of logback-access doesn't require renamed packages, as the required JARs are loaded from
_common class loader_.

Sample `logback.xml` reflecting the configuration from standard `$CATALINA_HOME/conf/logging.properties`
[logback.xml](https://github.com/tomcat-slf4j-logback/tomcat-slf4j-logback-config/blob/master/src/main/resources/assembly/conf/logback.xml).

## Tomcat Customization

#### Tomcat 9.0.x

After unpacking `apache-tomcat-9.0.x.zip`, one can run Tomcat by executing `$CATALINA_HOME/bin/startup.sh`. This will cause running
This starts Tomcat with standard java.util.logging enabled. The standard command line is:

    "java" \
        -Djava.util.logging.config.file="$CATALINA_HOME/conf/logging.properties"
        -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager
        -classpath "$CATALINA_HOME/bin/bootstrap.jar"
        -Dcatalina.base="$CATALINA_HOME"
        -Dcatalina.home="$CATALINA_HOME"
        -Djava.io.tmpdir="$CATALINA_HOME"
        org.apache.catalina.startup.Bootstrap start

Deleting `$CATALINA_HOME/conf/logging.properties` will replace `-Djava.util.logging.config.file` with
`-Dnop`.

Finally we must configure our tomcat-slf4j-logback integration:

* place our tomcat-juli JAR in `$CATALINA_HOME/bin`
* add `-Djuli-logback.configurationFile=<logback.xml location>` to `$JAVA_OPTS` in `setenv.sh`

Now Tomcat's internal logging goes through `org.apache.juli.logging.org.slf4j` and 
`org.apache.juli.logging.ch.qos.logback` to appenders configured in `$CATALINA_HOME/conf/logback.xml` (or
whatever file you set `juli-logback.configurationFile` variable to).

The final step is to configure `logback-access`. Now we don't have to deal with package manipulation.

Add the following `Valve` to `$CATALINA_HOME/conf/server.xml` to enable Logback Access logging:

    <Valve className="ch.qos.logback.access.tomcat.LogbackValve" quiet="true" />

Place properly configured `logback-access.xml` on `$CATALINA_HOME/conf` and place `logback-core`
and `logback-access` JARs into `$CATALINA_HOME/lib`. This won't cause problems with individual WARs'
slf4j+logback configuration, because `logback.xml` is read by `logback-classic` which is recommended
to reside in `WEB-INF/lib`. The only additional benefit is that WARs will see `logback-core`
through _common class loader_.

## Using Tomcat in Eclipse

1. Go to Window › Preferences › Server › Runtime Environments and add your server runtime as always
1. Go to Servers view and add server instance as always
1. Open server definition (RMB, Open or `F3`) and click <u>open launch configuration</u>
1. On _Arguments_ tab in _VM arguments_ add
    `-Djuli-logback.configurationFile="<absolute Tomcat home path>/conf/logback.xml"`

That's all. While creating server runtime instance, eclipse generates VM arguments using absolute paths (no
variables), so just copy the Tomcat home path and add `-Djuli-logback.configurationFile` argument.

Remember - Tomcat installation must be configured according to **Quick Start**.
