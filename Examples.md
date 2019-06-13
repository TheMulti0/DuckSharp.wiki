This page will be showing usage examples of the API.

For simple instant answers, you can do the following:
```cs
InstantAnswer answer;
using (DuckSharpClient client = new DuckSharpClient("DuckSharpWiki")
{
    answer = client.GetInstantAnswerAsync("Apple");
}
```