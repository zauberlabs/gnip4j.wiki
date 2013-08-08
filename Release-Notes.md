Gnip4j is distributed under the [Apache License, versión 2.0](http://www.apache.org/licenses/LICENSE-2.0) license. 
Gnip4j is distributed in using the
[Maven Central Repository](http://repo1.maven.org/maven2/com/zaubersoftware/gnip4j)

## Versions

### Gnip4j 1.1.1 (2013-08-08)

 * Bugfix: Rule encoding fix: when ASCII chars where encoded with default charset instead of using utf-8
 * enhace: DefaultUriStrategy can be parameterized with the publisher (twitter, tumblr, ...)
 * enhace: JRERemoteResourceProvider:  more verborragic error reporting

### Gnip4j 1.0

 * Updates to support the new API coming up on March 2012 ( not compatible with previous API )
 * Missing property order "type" for Geo.java ( thanks simonwg )
 * cannot deserialize properly for the geo coordinates ( thanks simonwg )
 * remove support for Apache HttpClient 


### Gnip4j 0.2

 * Added UriStrategy to generate URI to connect to Gnip endpoint

### Gnip4j 0.1

 * Fix "Usage" documentation (contributed by Adrian Petrescu)
 * Added twitterTimeZone to Actor (contributed by Rob Stanley)
 * Added support for the activity.geo.coordinates (contributed by chouck)
 * Return klout_score in activity.gnip object (if Klout is enabled for your Gnip account) (contributed by Adrian Petrescu)
 * Added support for fetching rules list from Gnip's REST API. (contributed by Adrian Petrescu)
 * Typos and better base64 implementation (contributed by Adrian Petrescu)

### Gnip4j 0.0

Initial Release. Only the streaming API is supported.