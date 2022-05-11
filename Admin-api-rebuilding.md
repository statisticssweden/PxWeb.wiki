If you have done the configuration of the admin api, it is possible to trigger Rebuild the menu of a database with a http-call.

The c#-method behind the endpoint is:
public HttpResponseMessage 
RebuildMenu(string database, bool languageDependent = true, string sortBy = "Title", bool buildSearchIndex = true)


**Example request**: https://{pxweb_domain_name}/api/admin/v1/menu/{database} <br>
**HTTP Method**: POST <br>
**Headers**: APIKey: {API key value}