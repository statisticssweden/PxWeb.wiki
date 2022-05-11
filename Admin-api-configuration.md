Content from a word document (PxWeb_REST_API.docx) written by  Statistics Finland
##### Statistics Finland 25 may 2021 <br> 
###### Miska Makkonen 

### PxWeb REST API

*PxWeb* provides a *REST API* for clearing cache items for authenticated clients. This is useful when some cached information is changed i.e. a batch job that creates new items that need to be visible in the *API* and in the *UI* immediately. The *REST API* allows a client to clear the cache items at once by performing a *DELETE* request.
<br>

**Example request**: https://{pxweb_domain_name}/api/admin/v1/cache <br>
**HTTP Method**: DELETE <br>
**Headers**: APIKey: {API key value}

#### **Configuration**
To allow an access for a certain client add an *APIKey* into *appsettings* or into environmental variables. This *APIKey* is then shared with the trusted client that appends it in the headers of the *DELETE* request.

**Example of ***web.config*** appsettings:**
```xml
<add key="APIKey" value="foobar" />
```

**Example of setting an environmental variable in Windows CMD:**
```code
set APIKey=foo
```
To restrict the access of the *API* for certain IP addresses configure the allowed addresses in *settings.config*.

**Example configuration allowing access from localhost:**<br>
```xml
<administration>
    <useIPFilter>True</useIPFilter>
    <ipAddresses>
        <ipAddress>127.0.0.1</ipAddress>
        <ipAddress>::1</ipAddress>
    </ipAddresses>
</administration>
```

#### **Monitoring**
REST API calls are logged into pxweb.log file. The log file can be searched with keyword *PXWeb.API.CacheController* to find log entries related to the cache clearing functionality.