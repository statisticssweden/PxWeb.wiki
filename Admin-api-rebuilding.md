If you have done the configuration of the admin api, it is possible to trigger Rebuild the menu of a database with a http-call. 

**Example request**: https://{pxweb_domain_name}/api/admin/v1/menu/{database} <br>
**HTTP Method**: POST <br>
**Headers**: APIKey: {API key value}

The c#-method that handle a call to the endpoint is:

public HttpResponseMessage 
RebuildMenu(string database, bool languageDependent = true, string sortBy = "Title", bool buildSearchIndex = true)
If you are not happy with the default values, other values should be passed as query parameters.
The options for sortBy are "Filename", "Matrix" and (the default) "Title".
