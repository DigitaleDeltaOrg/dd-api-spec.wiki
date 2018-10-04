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

