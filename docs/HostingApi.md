# pidginhost_sdk.HostingApi

All URIs are relative to *https://www.pidginhost.com*

Method | HTTP request | Description
------------- | ------------- | -------------
[**hosting_hosting_change_password_create**](HostingApi.md#hosting_hosting_change_password_create) | **POST** /api/hosting/hosting/{id}/change-password/ | 
[**hosting_hosting_list**](HostingApi.md#hosting_hosting_list) | **GET** /api/hosting/hosting/ | 
[**hosting_hosting_retrieve**](HostingApi.md#hosting_hosting_retrieve) | **GET** /api/hosting/hosting/{id}/ | 
[**hosting_hosting_revisions_retrieve**](HostingApi.md#hosting_hosting_revisions_retrieve) | **GET** /api/hosting/hosting/{id}/revisions/ | 
[**hosting_hosting_revisions_update**](HostingApi.md#hosting_hosting_revisions_update) | **PUT** /api/hosting/hosting/{id}/revisions/ | 
[**hosting_hosting_sites_create**](HostingApi.md#hosting_hosting_sites_create) | **POST** /api/hosting/hosting/{id}/sites/ | 
[**hosting_hosting_sites_deploys_create**](HostingApi.md#hosting_hosting_sites_deploys_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/deploys/ | 
[**hosting_hosting_sites_deploys_retrieve**](HostingApi.md#hosting_hosting_sites_deploys_retrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/deploys/{deploy_id}/ | 
[**hosting_hosting_sites_destroy**](HostingApi.md#hosting_hosting_sites_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_inventory_create**](HostingApi.md#hosting_hosting_sites_inventory_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/inventory/ | 
[**hosting_hosting_sites_list**](HostingApi.md#hosting_hosting_sites_list) | **GET** /api/hosting/hosting/{id}/sites/ | 
[**hosting_hosting_sites_names_create**](HostingApi.md#hosting_hosting_sites_names_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**hosting_hosting_sites_names_destroy**](HostingApi.md#hosting_hosting_sites_names_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/ | 
[**hosting_hosting_sites_names_list**](HostingApi.md#hosting_hosting_sites_names_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/names/ | 
[**hosting_hosting_sites_names_prove_create**](HostingApi.md#hosting_hosting_sites_names_prove_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/names/{name}/prove/ | 
[**hosting_hosting_sites_partial_update**](HostingApi.md#hosting_hosting_sites_partial_update) | **PATCH** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_releases_activate_create**](HostingApi.md#hosting_hosting_sites_releases_activate_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/activate/ | 
[**hosting_hosting_sites_releases_destroy**](HostingApi.md#hosting_hosting_sites_releases_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/releases/{release_id}/ | 
[**hosting_hosting_sites_releases_list**](HostingApi.md#hosting_hosting_sites_releases_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/releases/ | 
[**hosting_hosting_sites_retrieve**](HostingApi.md#hosting_hosting_sites_retrieve) | **GET** /api/hosting/hosting/{id}/sites/{domain}/ | 
[**hosting_hosting_sites_tokens_create**](HostingApi.md#hosting_hosting_sites_tokens_create) | **POST** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**hosting_hosting_sites_tokens_destroy**](HostingApi.md#hosting_hosting_sites_tokens_destroy) | **DELETE** /api/hosting/hosting/{id}/sites/{domain}/tokens/{token_id}/ | 
[**hosting_hosting_sites_tokens_list**](HostingApi.md#hosting_hosting_sites_tokens_list) | **GET** /api/hosting/hosting/{id}/sites/{domain}/tokens/ | 
[**hosting_hosting_upgrade_options_retrieve**](HostingApi.md#hosting_hosting_upgrade_options_retrieve) | **GET** /api/hosting/hosting/{id}/upgrade-options/ | 
[**hosting_hosting_usage_retrieve**](HostingApi.md#hosting_hosting_usage_retrieve) | **GET** /api/hosting/hosting/{id}/usage/ | 


# **hosting_hosting_change_password_create**
> HostingChangePasswordResponse hosting_hosting_change_password_create(id, change_password_request)

Change the cPanel password for this hosting service.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.change_password_request import ChangePasswordRequest
from pidginhost_sdk.models.hosting_change_password_response import HostingChangePasswordResponse
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | A unique integer value identifying this service.
    change_password_request = pidginhost_sdk.ChangePasswordRequest() # ChangePasswordRequest | 

    try:
        api_response = api_instance.hosting_hosting_change_password_create(id, change_password_request)
        print("The response of HostingApi->hosting_hosting_change_password_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_change_password_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this service. | 
 **change_password_request** | [**ChangePasswordRequest**](ChangePasswordRequest.md)|  | 

### Return type

[**HostingChangePasswordResponse**](HostingChangePasswordResponse.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_list**
> PaginatedHostingServiceList hosting_hosting_list(page=page, type=type)

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.paginated_hosting_service_list import PaginatedHostingServiceList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    page = 56 # int | A page number within the paginated result set. (optional)
    type = 'web' # str |  (optional) (default to 'web')

    try:
        api_response = api_instance.hosting_hosting_list(page=page, type=type)
        print("The response of HostingApi->hosting_hosting_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**| A page number within the paginated result set. | [optional] 
 **type** | **str**|  | [optional] [default to &#39;web&#39;]

### Return type

[**PaginatedHostingServiceList**](PaginatedHostingServiceList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_retrieve**
> HostingService hosting_hosting_retrieve(id)

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.hosting_service import HostingService
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | A unique integer value identifying this service.

    try:
        api_response = api_instance.hosting_hosting_retrieve(id)
        print("The response of HostingApi->hosting_hosting_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this service. | 

### Return type

[**HostingService**](HostingService.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_revisions_retrieve**
> StaticRevisions hosting_hosting_revisions_retrieve(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_revisions import StaticRevisions
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_revisions_retrieve(id)
        print("The response of HostingApi->hosting_hosting_revisions_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_revisions_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_revisions_update**
> StaticRevisions hosting_hosting_revisions_update(id, change_static_revisions_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.change_static_revisions_request import ChangeStaticRevisionsRequest
from pidginhost_sdk.models.static_revisions import StaticRevisions
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | 
    change_static_revisions_request = pidginhost_sdk.ChangeStaticRevisionsRequest() # ChangeStaticRevisionsRequest | 

    try:
        api_response = api_instance.hosting_hosting_revisions_update(id, change_static_revisions_request)
        print("The response of HostingApi->hosting_hosting_revisions_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_revisions_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **change_static_revisions_request** | [**ChangeStaticRevisionsRequest**](ChangeStaticRevisionsRequest.md)|  | 

### Return type

[**StaticRevisions**](StaticRevisions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |
**400** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_create**
> StaticSite hosting_hosting_sites_create(id, add_static_site_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.add_static_site_request import AddStaticSiteRequest
from pidginhost_sdk.models.static_site import StaticSite
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | 
    add_static_site_request = pidginhost_sdk.AddStaticSiteRequest() # AddStaticSiteRequest | 

    try:
        api_response = api_instance.hosting_hosting_sites_create(id, add_static_site_request)
        print("The response of HostingApi->hosting_hosting_sites_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 
 **add_static_site_request** | [**AddStaticSiteRequest**](AddStaticSiteRequest.md)|  | 

### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_deploys_create**
> StaticTicket hosting_hosting_sites_deploys_create(domain, id, open_static_deploy_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.open_static_deploy_request import OpenStaticDeployRequest
from pidginhost_sdk.models.static_ticket import StaticTicket
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    open_static_deploy_request = pidginhost_sdk.OpenStaticDeployRequest() # OpenStaticDeployRequest | 

    try:
        api_response = api_instance.hosting_hosting_sites_deploys_create(domain, id, open_static_deploy_request)
        print("The response of HostingApi->hosting_hosting_sites_deploys_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_deploys_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **open_static_deploy_request** | [**OpenStaticDeployRequest**](OpenStaticDeployRequest.md)|  | 

### Return type

[**StaticTicket**](StaticTicket.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  * Cache-Control -  <br>  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_deploys_retrieve**
> StaticDeploy hosting_hosting_sites_deploys_retrieve(deploy_id, domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_deploy import StaticDeploy
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    deploy_id = 'deploy_id_example' # str | 
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_deploys_retrieve(deploy_id, domain, id)
        print("The response of HostingApi->hosting_hosting_sites_deploys_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_deploys_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **deploy_id** | **str**|  | 
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticDeploy**](StaticDeploy.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_destroy**
> hosting_hosting_sites_destroy(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_instance.hosting_hosting_sites_destroy(domain, id)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_inventory_create**
> StaticInventory hosting_hosting_sites_inventory_create(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_inventory import StaticInventory
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_inventory_create(domain, id)
        print("The response of HostingApi->hosting_hosting_sites_inventory_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_inventory_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticInventory**](StaticInventory.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  * Cache-Control -  <br>  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_list**
> StaticSiteList hosting_hosting_sites_list(id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_site_list import StaticSiteList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_list(id)
        print("The response of HostingApi->hosting_hosting_sites_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**|  | 

### Return type

[**StaticSiteList**](StaticSiteList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_names_create**
> StaticName hosting_hosting_sites_names_create(domain, id, add_static_name_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.add_static_name_request import AddStaticNameRequest
from pidginhost_sdk.models.static_name import StaticName
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    add_static_name_request = pidginhost_sdk.AddStaticNameRequest() # AddStaticNameRequest | 

    try:
        api_response = api_instance.hosting_hosting_sites_names_create(domain, id, add_static_name_request)
        print("The response of HostingApi->hosting_hosting_sites_names_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_names_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **add_static_name_request** | [**AddStaticNameRequest**](AddStaticNameRequest.md)|  | 

### Return type

[**StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_names_destroy**
> hosting_hosting_sites_names_destroy(domain, id, name)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    name = 'name_example' # str | 

    try:
        api_instance.hosting_hosting_sites_names_destroy(domain, id, name)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_names_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **name** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_names_list**
> StaticNameList hosting_hosting_sites_names_list(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_name_list import StaticNameList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_names_list(domain, id)
        print("The response of HostingApi->hosting_hosting_sites_names_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_names_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticNameList**](StaticNameList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_names_prove_create**
> StaticName hosting_hosting_sites_names_prove_create(domain, id, name)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_name import StaticName
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    name = 'name_example' # str | 

    try:
        api_response = api_instance.hosting_hosting_sites_names_prove_create(domain, id, name)
        print("The response of HostingApi->hosting_hosting_sites_names_prove_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_names_prove_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **name** | **str**|  | 

### Return type

[**StaticName**](StaticName.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_partial_update**
> StaticSite hosting_hosting_sites_partial_update(domain, id, patched_update_static_site_request=patched_update_static_site_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.patched_update_static_site_request import PatchedUpdateStaticSiteRequest
from pidginhost_sdk.models.static_site import StaticSite
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    patched_update_static_site_request = pidginhost_sdk.PatchedUpdateStaticSiteRequest() # PatchedUpdateStaticSiteRequest |  (optional)

    try:
        api_response = api_instance.hosting_hosting_sites_partial_update(domain, id, patched_update_static_site_request=patched_update_static_site_request)
        print("The response of HostingApi->hosting_hosting_sites_partial_update:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_partial_update: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **patched_update_static_site_request** | [**PatchedUpdateStaticSiteRequest**](PatchedUpdateStaticSiteRequest.md)|  | [optional] 

### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_releases_activate_create**
> hosting_hosting_sites_releases_activate_create(domain, id, release_id, activate_static_release_request=activate_static_release_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.activate_static_release_request import ActivateStaticReleaseRequest
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    release_id = 'release_id_example' # str | 
    activate_static_release_request = pidginhost_sdk.ActivateStaticReleaseRequest() # ActivateStaticReleaseRequest |  (optional)

    try:
        api_instance.hosting_hosting_sites_releases_activate_create(domain, id, release_id, activate_static_release_request=activate_static_release_request)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_releases_activate_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **release_id** | **str**|  | 
 **activate_static_release_request** | [**ActivateStaticReleaseRequest**](ActivateStaticReleaseRequest.md)|  | [optional] 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |
**503** |  |  -  |
**400** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_releases_destroy**
> hosting_hosting_sites_releases_destroy(domain, id, release_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    release_id = 'release_id_example' # str | 

    try:
        api_instance.hosting_hosting_sites_releases_destroy(domain, id, release_id)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_releases_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **release_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_releases_list**
> StaticReleaseList hosting_hosting_sites_releases_list(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_release_list import StaticReleaseList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_releases_list(domain, id)
        print("The response of HostingApi->hosting_hosting_sites_releases_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_releases_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticReleaseList**](StaticReleaseList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_retrieve**
> StaticSite hosting_hosting_sites_retrieve(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_site import StaticSite
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_retrieve(domain, id)
        print("The response of HostingApi->hosting_hosting_sites_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticSite**](StaticSite.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_tokens_create**
> CreatedStaticToken hosting_hosting_sites_tokens_create(domain, id, create_static_token_request)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.create_static_token_request import CreateStaticTokenRequest
from pidginhost_sdk.models.created_static_token import CreatedStaticToken
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    create_static_token_request = pidginhost_sdk.CreateStaticTokenRequest() # CreateStaticTokenRequest | 

    try:
        api_response = api_instance.hosting_hosting_sites_tokens_create(domain, id, create_static_token_request)
        print("The response of HostingApi->hosting_hosting_sites_tokens_create:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_tokens_create: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **create_static_token_request** | [**CreateStaticTokenRequest**](CreateStaticTokenRequest.md)|  | 

### Return type

[**CreatedStaticToken**](CreatedStaticToken.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** |  |  * Cache-Control -  <br>  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_tokens_destroy**
> hosting_hosting_sites_tokens_destroy(domain, id, token_id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 
    token_id = 'token_id_example' # str | 

    try:
        api_instance.hosting_hosting_sites_tokens_destroy(domain, id, token_id)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_tokens_destroy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 
 **token_id** | **str**|  | 

### Return type

void (empty response body)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No response body |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_sites_tokens_list**
> StaticTokenList hosting_hosting_sites_tokens_list(domain, id)

Adds :class:`~account.iam_enforcement.IAMActionPermission` as an
intersection with the route's existing permission classes (spec §6).

Detail routes (``self.detail``) defer the role/scope check to
``has_object_permission`` so the account-scoped ``get_object`` answers 404
for foreign IDs before any role denial; every other route enforces in
``has_permission``. A detail action that never calls ``get_object`` would
skip enforcement — the route probes pin the denial for each route.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.static_token_list import StaticTokenList
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    domain = 'domain_example' # str | 
    id = 56 # int | 

    try:
        api_response = api_instance.hosting_hosting_sites_tokens_list(domain, id)
        print("The response of HostingApi->hosting_hosting_sites_tokens_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_sites_tokens_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **domain** | **str**|  | 
 **id** | **int**|  | 

### Return type

[**StaticTokenList**](StaticTokenList.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |
**503** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_upgrade_options_retrieve**
> HostingUpgradeOptions hosting_hosting_upgrade_options_retrieve(id)

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.hosting_upgrade_options import HostingUpgradeOptions
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | A unique integer value identifying this service.

    try:
        api_response = api_instance.hosting_hosting_upgrade_options_retrieve(id)
        print("The response of HostingApi->hosting_hosting_upgrade_options_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_upgrade_options_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this service. | 

### Return type

[**HostingUpgradeOptions**](HostingUpgradeOptions.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |
**409** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **hosting_hosting_usage_retrieve**
> HostingUsage hosting_hosting_usage_retrieve(id)

List web hosting by default. Request static hosting explicitly while older clients expect cPanel.

### Example

* Api Key Authentication (tokenAuth):
* Api Key Authentication (cookieAuth):

```python
import pidginhost_sdk
from pidginhost_sdk.models.hosting_usage import HostingUsage
from pidginhost_sdk.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://www.pidginhost.com
# See configuration.py for a list of all supported configuration parameters.
configuration = pidginhost_sdk.Configuration(
    host = "https://www.pidginhost.com"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: tokenAuth
configuration.api_key['tokenAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['tokenAuth'] = 'Bearer'

# Configure API key authorization: cookieAuth
configuration.api_key['cookieAuth'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['cookieAuth'] = 'Bearer'

# Enter a context with an instance of the API client
with pidginhost_sdk.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pidginhost_sdk.HostingApi(api_client)
    id = 56 # int | A unique integer value identifying this service.

    try:
        api_response = api_instance.hosting_hosting_usage_retrieve(id)
        print("The response of HostingApi->hosting_hosting_usage_retrieve:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling HostingApi->hosting_hosting_usage_retrieve: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique integer value identifying this service. | 

### Return type

[**HostingUsage**](HostingUsage.md)

### Authorization

[tokenAuth](../README.md#tokenAuth), [cookieAuth](../README.md#cookieAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** |  |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

