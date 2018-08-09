# HTTP Proxy

HTTP Proxy is module that uses core Gsb4j and exposes HTTP endpoints to check URLs against Google Safe Browsing API. Besides being a quick grab-and-run application, HTTP proxy module is supposed to be a sample project to illustrate how Gsb4j can be used. This module illustrates all things necessary to use Gsb4j - declaring dependency in POM, bootstrapping Gsb4j, getting API client implementation instances, using them to check URLs, and shutdown.

README section [here](https://github.com/bazi/gsb4j#http-proxy) has steps on how to launch HTTP proxy. Here are some more details that may not be mentioned there.

## Setting a custom port
By default HTTP proxy listens on port 8080. You can set your custom port using `http.port` system property as shown below:

    java -Dhttp.port=8029 -Dapi.key=AIza*******************************qwSg -jar gsb4j-http-${version}.jar

## Internals
Internally, embedded Jetty web server is used to host HTTP endpoints. Web server is configured to work with gzip payload compression algorithm.
