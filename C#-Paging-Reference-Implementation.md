The sample below uses the Open Source [RestSharp](https://github.com/restsharp/RestSharp) client and the Open Source [NewtonSoft Json.NET](https://github.com/JamesNK/Newtonsoft.Json) package.

```C#
private static List<T> GetResultInPages<T>(string serviceUri, string requestUri, int pageSize) where T : class, new()
{
	var list = new List<T>();
	var client = new RestClient(serviceUri);
	client.AddHandler("application/json", NewtonsoftJsonSerializer.Default);
	var page = 1;
	bool moreData;
	do
	{
		var request = new RestRequest(requestUri).AddParameter("pageSize", pageSize).AddParameter("page", page);
		var result = client.Get<BaseListResponse<T>>(request);
		if (!result.IsSuccessful)
		{
			try
			{
				var error = JsonConvert.DeserializeObject<FriendlyError>(result.Content);
				// Handle error. Error information in standard error block.
			}
			catch (Exception)
			{
				// Handle Non-DD-API-standard error.
			}
			return list;
		}

		var itemCount = result.Data.Result.Count;
		page++;
		list.AddRange(result.Data.Result);
		moreData = result.Data.Links.TotalObjectCount > list.Count;
	} while (moreData);

	return list;
}
```

public class BaseListResponse<T> : BaseResponseHeader where T : class, new()
	{
		[JsonProperty("paging")] public PageLinks Paging { set; get; }
		[JsonProperty("results")] public List<T> Results { set; get; }
	}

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

	public class BaseResponseHeader
	{
		[JsonProperty("provider")] public Provider Provider { set; get; }
	}

	public class Provider
	{
		[JsonProperty("name")] public string Name { set; get; }
		[JsonProperty("supportUrl", NullValueHandling = NullValueHandling.Ignore)] public string SupportUrl { set; get; }
		[JsonProperty("apiVersion")] public string ApiVersion { set; get; }
		[JsonProperty("responseType")] public string ResponseType { set; get; }
		[JsonProperty("responseTimestamp")] public DateTime ResponseTimeStamp { set; get; }
	}


