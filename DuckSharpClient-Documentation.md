## [DuckSharpClient](https://github.com/TheMulti0/DuckSharp/blob/master/DuckSharp/DuckSharpClient.cs)
In this page we are going to go through the public methods of [DuckSharpClient](https://github.com/TheMulti0/DuckSharp/blob/master/DuckSharp/DuckSharpClient.cs). <br />


### [Constructor](https://github.com/TheMulti0/DuckSharp/blob/ac31fc5981692677cc642cc6db7735a3abbb1d41/DuckSharp/DuckSharpClient.cs#L32)

The constructor of the client has 3 optional parameters:
  - `string applicationName: 'DuckSharp'` - [The application name that will refer to the API](https://duck.co/help/privacy/t) (it is set to `'DuckSharp'` by default). <br />
  - `bool allowHtml: true` - The boolean that indicates whether the response will include HTML in text, for example; bold and italics (it is set to `true` by default). <br />
  - `bool allowDisambiguation: true` - The boolean that indicates whether the response will include [disambiguation answer](https://duckduckgo.com/?q=apple&ia=meanings) results. It is set to `true` by default.
  - [`HttpClient`](https://msdn.microsoft.com/en-us/library/system.net.http.httpclient(v=vs.118).aspx) `client: null` - Used for using a custom HttpClient.
  - `bool disposeClient: true` - The boolean that indicates whether disposing the DuckSharpClient will dispose the HttpClient (`true` by default).

### [Dispose](https://github.com/TheMulti0/DuckSharp/blob/ac31fc5981692677cc642cc6db7735a3abbb1d41/DuckSharp/DuckSharpClient.cs#L42)

**Returns:** `void` <br />
The client implements the interface [`IDisposable`](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable), meaning it can be disposed (and used in `using` statements).

### [GetInstantAnswerAsync](https://github.com/TheMulti0/DuckSharp/blob/ac31fc5981692677cc642cc6db7735a3abbb1d41/DuckSharp/DuckSharpClient.cs#L51)

**Returns:** `Task<InstantAnswer>` <br />
The method `GetInstantAnswerAsync` requires a parameter:
 - `string query` - This is the string value that will be searched and `InstantAnswer` will be found with.
However it does have another optional parameter:
 - [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) `token: default` - The optional cancellation token that can be used to cancel the task (async operation) while it runs (It is set to an empty [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) by default).

### [GetBangRedirectAsync](https://github.com/TheMulti0/DuckSharp/blob/ac31fc5981692677cc642cc6db7735a3abbb1d41/DuckSharp/DuckSharpClient.cs#L65)

**Returns:** `Task<string>` <br />
The method `GetInstantAnswerAsync` requires a parameter:
 - `string query` - This is the source the link will redirect to and the query it will give the source.
However it does have another optional parameter:
 - [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) `token: default` - The optional cancellation token that can be used to cancel the task (async operation) while it runs (It is set to an empty [`CancellationToken`](https://docs.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken) by default).