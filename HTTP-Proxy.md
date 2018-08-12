# HTTP Proxy

HTTP Proxy is module that uses core Gsb4j and exposes HTTP endpoints to check URLs against Google Safe Browsing API. Besides being a quick grab-and-run application, HTTP proxy module is supposed to be a sample project to illustrate how Gsb4j can be used. This module illustrates all things necessary to use Gsb4j - declaring dependency in POM, bootstrapping Gsb4j, getting API client implementation instances, using them to check URLs, and shutdown.

README section [here](https://github.com/bazi/gsb4j#http-proxy) has steps on how to launch HTTP proxy. Here are some more details that may not be mentioned there.

## Setting a custom port
By default HTTP proxy listens on port 8080. You can set your custom port using `http.port` system property as shown below:

    java -Dhttp.port=8029 -Dapi.key=AIza...qwSg -jar gsb4j-http-${version}.jar

## Endpoints
HTTP proxy has the following endpoints:
- `GET /gsb4j/api/lookup` - Lookup API endpoint, URLs supplied as **url** query parameter
- `GET /gsb4j/api/update` - Update API endpoint, URLs supplied as **url** query parameter

URLs supplied as **url** parameter **shall be URL-encoded**. This makes sure that Gbs4j receives the exact URL you intended to check. **Dismissing URL-encoding may lead to confusions and mismatches between what you intended to check and what actually Gsb4j received**.

So a URL like `http://testsafebrowsing.appspot.com/apiv4/ANY_PLATFORM/MALWARE/URL/?param1=value1` shall be supplied as `http%3A%2F%2Ftestsafebrowsing.appspot.com%2Fapiv4%2FANY_PLATFORM%2FMALWARE%2FURL%2F%3Fparam1%3Dvalue1`.

### Responses
Successful responses have a JSON payload. JSON object has a single property with name `matches`. This is a list of objects representing threats. If this list is empty, then the supplied URL is considered safe.
```json
{
  "matches": [
    {
      "threatType": "MALWARE",
      "platformType": "ALL_PLATFORMS"
    }
  ]
}
```

### Examples
Here are some example requests to HTTP proxy running on local host.
```bash
curl http://localhost:8080/gsb4j/api/lookup?url=example.com
curl http://localhost:8080/gsb4j/api/update?url=http%3A%2F%2Ftestsafebrowsing.appspot.com%2Fapiv4%2FANY_PLATFORM%2FMALWARE%2FURL%2F%3Fparam1%3Dvalue1
```
## Web server
Internally, embedded Jetty web server is used to host HTTP endpoints. Web server is configured to work with gzip payload compression algorithm.
