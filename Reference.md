# Gnip4j Reference Documentation

## Authors

 * Juan F. Codagnone
 * Guido Marucci Blas
 * Martin Silva

## Legal Notice

Copyright 2011 Zauber S.A. All Rights Reserved.

Copies of this document may be made for your own use and for
distribution to others, provided that you do not charge any fee for such
copies and further provided that each copy contains this Copyright
Notice, whether distributed in print or electronically.

## Welcome to Gnip4j

Welcome to gnip4j! In this part of the reference guide we
will explore everything you need to know in order to use gnip4j
effectively.

## Introduction

### Overview

Gnip4j is an Open Source (ASFL 2.0) library to access and process Activities (tweets)
from the [Gnip API](http://docs.gnip.com/w/page/23724581/Gnip-Full-Documentation).

**Warning**: Because library is in an early stage, it does not support all the API operations.

### Available Artifacts

The library provides the following artifacts:


  * `gnip4-core`: Self-Contained implementation of the API.
  * `gnip4-http`: Provides an implementation that uses
    [Apache HttpClient](http://hc.apache.org/httpcomponents-client-ga/)
    instead of standard
    [JDK UrlConnection](http://download.oracle.com/javase/6/docs/api/java/net/URLConnection.html)
    to connect to the Gnip host.
  * `gnip4j-mule-transport`: Provides a [Mule ESB](http://www.mulesoft.org/) transport

#### Maven Support

Following the best practices of [Maven](http://maven.apache.org/)
it is recommended to declare all the available artifacts in the  [dependencyManagement](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html):

```xml
    <dependencyManagment>
       <dependency>
          <groupId>com.zaubersoftware.gnip4j</groupId>
          <artifactId>gnip4j-core</artifactId>
          <version>${gnip4j.version}</version>
       </dependency>
       <dependency>
          <groupId>com.zaubersoftware.gnip4j</groupId>
          <artifactId>gnip4j-http</artifactId>
          <version>${gnip4j.version}</version>
       </dependency>
       <dependency>
          <groupId>com.zaubersoftware.gnip4j.mule</groupId>
          <artifactId>gnip4j-mule-transport</artifactId>
          <version>${gnip4j.version}</version>
       </dependency>
    </dependencyManagment>
    ...
    <properties>
        <gnip4j.version>0.0</gnip4j.version>
    </properties>
```

And then in the `<dependencies>` section
of the module that need to use gnip4j add the core dependency:

```xml
    <dependency>
        <groupId>com.zaubersoftware.gnip4j</groupId>
        <artifactId>gnip4j-core</artifactId>
    </dependency>
```

If want to use the `gnip-http` artifact then you need to also add:

```xml
    <dependency>
        <groupId>com.zaubersoftware.gnip4j</groupId>
        <artifactId>gnip4j-http</artifactId>
    </dependency>
```

### Library dependencies

We had tried to keep dependencies to the bare minimum: No Apache's commons-lang,
no Google's guava, no Spring in the `gnip4j-core` artifact.
The only mandatory dependencies are the [Jackson's JSON parser](http://jackson.codehaus.org).

The other modules, may have broader dependencies (for example `gnip4j-http` has `commons-client`).

#### Service Provider Interfaces

The library looks up at run-time if there are some classes available so it can provide
an advanced feature. This is implemented as [SPIs](http://en.wikipedia.org/wiki/Service_provider_interface).

##### Logging

Gnip4j use extensively logging to help developers trace all the actions. When the
library is first used it searches for [SLF4j](http://www.slf4j.org/).
If it is present (gnip4j searches for the class `org.slf4j.Logger`)
then slf4j will be used. If it is not present then logging will not be used at all.

For more information, take a look at the code at package: `com.zaubersoftware.gnip4j.api.support.logging`.

###### Example: configuring gnip4p & slf4j $ Log4j

```xml
    <!-- BEGIN: Logging -->
    <dependency>
        <groupId>org.slf4j</groupId>
        <artifactId>slf4j-log4j12</artifactId>
        <scope>runtime</scope>
    </dependency>
    <dependency>
        <groupId>log4j</groupId>
        <artifactId>log4j</artifactId>
        <scope>runtime</scope>
    </dependency>
    <!-- END: Logging -->
```

And you can write a `log4j.properties` to
trace all gnip4j logging:

```
    log4j.rootLogger=ERROR, stdout

    log4j.logger.com.zaubersoftware.gnip4j=trace

    log4j.appender.stdout=org.apache.log4j.ConsoleAppender
    log4j.appender.stdout.layout=org.apache.log4j.PatternLayout
    # Print the date in ISO 8601 format
    log4j.appender.stdout.layout.ConversionPattern=%d{mm\:ss,SSS} [%t] %-5p %c{1} - %m%n
```

### Base64

When using the `JRERemoteResourceProvider` implementation
(that's the one that uses [JDK UrlConnection](http://download.oracle.com/javase/6/docs/api/java/net/URLConnection.html) to connect to the Gnip host)
user and password authentication information need to be sent coded in base64.

For now the default SPI implementation uses `sun.misc.BASE64Encoder`,
but as this will not be available in all JRE implementations (for example: Android),
there is room for others SPI implementations. Package:
`com.zaubersoftware.gnip4j.api.support.base64`.

**NOTE**: This is not required if using `gnip4-http` implementation
(class `HttpClientRemoteResourceProvider`).

### JMX

Gnip4j exports some stats using JMX. As not all JRE supports JMX; this is
feature is provided as SPI. If JMX is not available, then gnip4j won't export
any information.

## API Usage

Gnip4j provides an anemic interface to access Gnip services. This interface is called
`GnipFacade` (`DefaultGnipFacade` is one of the available implementations).

### Consuming activities from the PowerTrack Stream

To consume an [activity stream](http://docs.gnip.com/w/page/23724581/Gnip-Full-Documentation#StreamingHTTP)
you first need to know the subdomain name of the stream, and it's data collector id.

#### Getting Stream domain and data collector id

If you log-in into your gnip account, you should reach to the following screen:

            <para>
            <inlinemediaobject>
                <imageobject>
                    <imagedata fileref="./images/powertrackdashboard.jpg"
                        align="center" valign="middle"/>
                </imageobject>
            </inlinemediaobject>
            </para>

In this example, the username is `acme`, the hostname `acme-powertrack`,
and the data collector id is `1`.

### Consuming the stream

First you must have an instance of `GnipFacade`. Usually you will have
an unique instance of the facade and multiples streams for different data collectors.

```java
    final String domain = "acme-powertrack";
    final String username = "acme";
    final String password = "******";

    final GnipFacade gnip = new DefaultGnipFacade(
        new JRERemoteResourceProvider(
                new InmutableGnipAuthentication(username, password)));
```

`JRERemoteResourceProvider` is an implementation of `RemoteResourceProvider`
that connects to the remote HTTP Server. If you are using gnip4j as a part of a integration-test / big unit test,
you will probably want to mock that implementation so it does not connect to network.

After creating the facade, you must retrieve a `GnipStream`.

```java
    final long dataCollectorId = 1;
    final AtomicInteger counter = new AtomicInteger();
    final StreamNotification observer = new StreamNotificationAdapter() {
        @Override
        public void notify(final Activity activity, final GnipStream stream) {
            final int i = counter.getAndIncrement();
            System.out.println(i + "-" + activity.getBody()
                                 + " " + activity.getGnip().getMatchingRules());
            if (i >= 10) {
                stream.close();
            }
        }
    };
    final GnipStream stream = gnip.createStream(domain, dataCollectorId, observer);
    stream.await();
```

When you don't want to process any more activity you **MUST** call
the `close` method to release resources (the http socket, some threads, JMX registrations).

The `await` method is provided for those programs that need to wait
until the stream is closed (for example a simple java main or a test).

As you may see, all the activities in the stream are notified using the observer interface
`StreamNotification`.

```java
    public interface StreamNotification {
        void notify(Activity activity, GnipStream stream);

        void notifyConnectionError(TransportGnipException e);

        void notifyReConnectionError(GnipException e);

        void notifyReConnectionAttempt(int attempt, long waitTime);
    }
```

The implementation `StreamNotificationAdapter` is provided to ease usage.

Gnip4j handles errors in the stream (for example: unexpected data format, network problems) reconnecting
using an exponential back off algorithm. User is notified about these actions.

### Activity Processing

For the processing of the stream, one thread which  read from the remote socket is launched,
and it also parses the json. After the parsing, it delegates the execution to an
[ExecutorService](http://download.oracle.com/javase/6/docs/api/java/util/concurrent/ExecutorService.html)

If none executor service was provided, an internal executor service is created for that stream

## Monitoring

Monitoring is an important part of any piece of software.

### Recollecting Stats

By default, `DefaultGnipFacade` stream's collects stats about the state of the stream.

These are the collected metrics:

  * Transfered Bytes
  * Last Transfered Bytes Date
  * Transfered Activities
  * Last Transfered Activities Date
  * Number of reconnection attempt
  * Last  reconnection attempt Date
  * Number of successful reconnections
  * Last successful reconnection Date

Example:

```java
    final GnipStream stream = ...;
    final StreamStats stats = stream.getStreamStats();
    System.out.println("Bytes: " + stats.getTransferedBytes());
    System.out.println("Activities: " + stats.getTransferedActivities());
    System.out.println("Last Activity Date: " + new Date(stats.getLastTransferedActivityDate()));
```

### JMX

The stream's stats is exported using JMX by default (if platform supports it).
These stats are located in the MBean named `com.zaubersoftware.gnip4j.streams.DDDDDDD-ID`
where `DDDDDDD` is the stream domain, and `ID` is the collector's id.

        <inlinemediaobject>
                <imageobject>
                    <imagedata fileref="./images/jmxconsole.png"
                        align="center" valign="middle"/>
                </imageobject>
        </inlinemediaobject>


JMX monitoring can be turned off using `facade.setUseJMX(false)`.

## Mule Integration

Gnip4j provides a Mule Transport to receive incoming activities from a stream.
The following example will print incoming activities ids:

`mule-config.xml`

```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <mule xmlns="http://www.mulesoft.org/schema/mule/core"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xmlns:gnip="http://labs.zaubersoftware.com/schema/gnip4j/transport"
        xsi:schemaLocation="
           http://www.mulesoft.org/schema/mule/core
           http://www.mulesoft.org/schema/mule/core/3.1/mule.xsd
           http://labs.zaubersoftware.com/schema/gnip4j/transport
           http://labs.zaubersoftware.com/schema/gnip4j/transport/0.0/mule-gnip.xsd">

        <gnip:connector name="gnipConnector" username="${gnip.username}"
                                             password="${gnip.password}"/>

        <flow name="incomingGnip">
            <gnip:inbound-endpoint  address="gnip://${gnip.domain}/${gnip.datacollector}" />
            <logger level="ERROR"  message="activity arrived  #[bean:id]"/>
        </flow>
    </mule>
```
`pom.xml`

```xml
    ...
    <dependencies>
      <dependency>
          <groupId>com.zaubersoftware.gnip4j.mule</groupId>
          <artifactId>gnip4j-mule-transport</artifactId>
          <version>${project.version}</version>
      </dependency>
    </dependencies>

    <build>
      <plugins>
      <plugin>
          <groupId>org.mule.tools</groupId>
          <artifactId>maven-mule-plugin</artifactId>
          <version>1.5</version>
          <extensions>true</extensions>
          <configuration>
              <inclusions>
                  <inclusion>
                      <groupId>com.zaubersoftware.gnip4j.mule</groupId>
                      <artifactId>gnip4j-mule-transport</artifactId>
                  </inclusion>
              </inclusions>
          </configuration>
      </plugin>
      </plugins>
    </build>
```