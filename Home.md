# Message Handlers

## Measuring HTTP call times

The MeasurementHandler measures the time it takes to perform an HTTP call and logs structured results to a provided logger.

```cs
var handler = new MeasurementHandler(myLogger);
var client = new HttpClient(handler);
client.GetAsync(myUrl);
```

## Retrying HTTP calls upon errors

The RetryHandler allows to retry failed HTTP calls.

```cs
var handler = new RetryHandler(new HttpClientHandler(), 3, 500, myLogger);
var client = new HttpClient(handler);
client.GetAsync(myUrl);
```

## Caching HTTP GET calls

The InMemoryCacheHandler allows to cache HTTP GET results, and allows to specify different cache expiration times per `HttpStatusCode`. For example, a successful call could be cached for 1h, but a 500 InternalServerError only for 10s.

```cs
var handler = new InMemoryCacheHandler(new HttpClientHandler());
var client = new HttpClient(handler);
client.GetAsync(myUrl);
client.GetAsync(myUrl); // it retrieves the 2nd call to the same URL from cache
```

## Combining message handlers

```cs
var handler = new RetryHandler(new MeasurementHandler(myLogger), 3, 500, myLogger);
var client = new HttpClient(handler);
client.GetAsync(myUrl);
```

# Extension methods

## Extensions related to System.Net.Http.HttpContent

To serialize `HttpContent` to an object: 

```cs
HttpContent content;
Foo myFoo = await content.ReadAsStringAsync<Foo>();
```

```cs
Foo myData;
HttpContent content = myData.ToHttpContent();
```

## Extension related to System.Net.Http.HttpResponseMessage

`LogIfNotSuccessStatusCode` and `LogAndThrowIfNotSuccessStatusCode` log unsuccessful response status and throw an exception if necessary.

```cs
HttpResponseMessage response;
response.LogAndThrowIfNotSuccessStatusCode(logger);
```

## Extension methods to create Data URIs

`DownloadImageAndConvertToDataUri` allows to reference a URL to download an image and convert it to a valid Data URL.

```cs
"http://example.com/example.jpg".DownloadImageAndConvertToDataUri(logger, fileInfo, messageHandler);
```