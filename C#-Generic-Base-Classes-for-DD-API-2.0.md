This page contains implementations of the base classes for the DD-API 2.0 specification in C#.

The code below uses the Open Source [RestSharp](https://github.com/restsharp/RestSharp) client and the Open Source [NewtonSoft Json.NET](https://github.com/JamesNK/Newtonsoft.Json) package.

```C#
public class BaseListResponse<T> : BaseResponseHeader where T : class, new()
{
	[JsonProperty("paging")] public PageLinks Paging { set; get; }
	[JsonProperty("results")] public List<T> Results { set; get; }
}
```

```C#
public class PageLinks
{
	[JsonProperty("totalObjectCount")] public int TotalObjectCount { set; get; }
	[JsonProperty("maxPageSize")] public int MaxPageSize { set; get; }
	[JsonProperty("minPageSize")] public int MinPageSize { set; get; } = 1;
	[JsonProperty("self", NullValueHandling = NullValueHandling.Ignore)] public string Self { set; get; }
	[JsonProperty("first", NullValueHandling = NullValueHandling.Ignore)] public string First { set; get; }
	[JsonProperty("prev")] public string Prev { set; get; }
	[JsonProperty("next")] public string Next { set; get; }
	[JsonProperty("last", NullValueHandling = NullValueHandling.Ignore)] public string Last { set; get; }
}
```

```C#
public class BaseResponseHeader
{
	[JsonProperty("provider")] public Provider Provider { set; get; }
}
```

```C#
public class Provider
{
	[JsonProperty("name")] public string Name { set; get; }
	[JsonProperty("supportUrl", NullValueHandling = NullValueHandling.Ignore)] public string SupportUrl { set; get; }
	[JsonProperty("apiVersion")] public string ApiVersion { set; get; }
	[JsonProperty("responseType")] public string ResponseType { set; get; }
	[JsonProperty("responseTimestamp")] public DateTime ResponseTimeStamp { set; get; }
}
```

