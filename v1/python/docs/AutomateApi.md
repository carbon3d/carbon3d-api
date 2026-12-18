# carbon3d.AutomateApi

All URIs are relative to *https://api.carbon3d.com/v1*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_automate_parts**](AutomateApi.md#get_automate_parts) | **GET** /automate/parts | Fetch Automate parts


# **get_automate_parts**
> AutomatePartsResponse get_automate_parts(limit, cursor=cursor, filename=filename, group=group, received_after=received_after)

Fetch Automate parts

Gets the parts uploaded to Automate through File Uploader that match an exact `filename` or `group`, most recent first, with their preparation and build placement status.  Exactly one of `filename` or `group` is required.  Notes: - A part appears once Carbon has begun processing it, usually within about 2 minutes of upload. An empty result means the file has not been received yet, or no such file exists. - Files that match no active Automate pipeline do not appear. - Filenames longer than 255 characters fail to process, and parts received before filenames were recorded cannot be found by `filename`. - Only parts received after `received_after` are returned. It defaults to 30 days ago. - To track progress, poll this endpoint at a modest interval. All API requests share a limit of 200 requests per 10 seconds. - `build_uuids` cannot yet be looked up with `GET /builds`. - `failure_reason` is a short fixed message and is null unless the status is `failed`. 

### Example

* Bearer (JWT) Authentication (bearerAuth):
```python
from __future__ import print_function
import time
import carbon3d
from carbon3d.rest import ApiException
from pprint import pprint
# Defining the host is optional and defaults to https://api.carbon3d.com/v1
# See configuration.py for a list of all supported configuration parameters.
configuration = carbon3d.Configuration(
    host = "https://api.carbon3d.com/v1"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization (JWT): bearerAuth
configuration = carbon3d.Configuration(
    access_token = 'YOUR_BEARER_TOKEN'
)

# Enter a context with an instance of the API client
with carbon3d.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = carbon3d.AutomateApi(api_client)
    limit = 100 # int | Max records to return (default to 100)
cursor = '' # str | Cursor for paginating through data (e.g. dXNlcjpXMDdRQ1JQQTQ=d) (optional) (default to '')
filename = 'filename_example' # str | Exact filename of the uploaded part (case-sensitive), as shown in the APP uploaded files list. It includes the watched folder name, e.g. `Molds/part.stl`. Required unless `group` is given. (optional)
group = 'group_example' # str | Exact group name of the uploaded parts (case-sensitive). Required unless `filename` is given. (optional)
received_after = '2013-10-20T19:20:30+01:00' # datetime | Only return parts received after this timestamp. Defaults to 30 days ago. (optional)

    try:
        # Fetch Automate parts
        api_response = api_instance.get_automate_parts(limit, cursor=cursor, filename=filename, group=group, received_after=received_after)
        pprint(api_response)
    except ApiException as e:
        print("Exception when calling AutomateApi->get_automate_parts: %s\n" % e)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **int**| Max records to return | [default to 100]
 **cursor** | **str**| Cursor for paginating through data (e.g. dXNlcjpXMDdRQ1JQQTQ&#x3D;d) | [optional] [default to &#39;&#39;]
 **filename** | **str**| Exact filename of the uploaded part (case-sensitive), as shown in the APP uploaded files list. It includes the watched folder name, e.g. &#x60;Molds/part.stl&#x60;. Required unless &#x60;group&#x60; is given. | [optional] 
 **group** | **str**| Exact group name of the uploaded parts (case-sensitive). Required unless &#x60;filename&#x60; is given. | [optional] 
 **received_after** | **datetime**| Only return parts received after this timestamp. Defaults to 30 days ago. | [optional] 

### Return type

[**AutomatePartsResponse**](AutomatePartsResponse.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Expected response to a valid request |  -  |
**400** | Exactly one of &#x60;filename&#x60; or &#x60;group&#x60; is required, or a parameter is invalid |  -  |
**502** | An upstream service failed. Safe to retry. |  -  |
**504** | An upstream service timed out. Safe to retry. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

