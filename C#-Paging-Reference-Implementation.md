The sample below uses the Open Source [RestSharp](https://github.com/restsharp/RestSharp) client and the Open Source [NewtonSoft Json.NET](https://github.com/JamesNK/Newtonsoft.Json) package.

The C# base classes can be found [here](https://github.com/DigitaleDeltaOrg/dd-api-spec/wiki/C%23-Generic-Base-Classes-for-DD-API-2.0).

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

