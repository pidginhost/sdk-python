# PatchedHTTPRouteRequest

New routes use HTTP by default. Omit enable_tls on updates to keep the current listener.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**namespace** | **str** |  | [optional] 
**hostnames** | **List[str]** | List of hostnames to route (e.g., [\&quot;example.com\&quot;, \&quot;www.example.com\&quot;]) | [optional] 
**backend_service_name** | **str** | Name of the backend Kubernetes Service | [optional] 
**backend_service_port** | **int** | Port of the backend Service | [optional] 
**backend_namespace** | **str** | Namespace of the backend Service | [optional] [default to 'default']
**path_prefix** | **str** | Path prefix to match (default: /) | [optional] [default to '/']
**enable_tls** | **bool** | Attach the route to the Gateway listener named https. New clusters do not have one: add it with your own certificate first, as the cluster documentation shows. | [optional] 

## Example

```python
from pidginhost_sdk.models.patched_http_route_request import PatchedHTTPRouteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of PatchedHTTPRouteRequest from a JSON string
patched_http_route_request_instance = PatchedHTTPRouteRequest.from_json(json)
# print the JSON string representation of the object
print(PatchedHTTPRouteRequest.to_json())

# convert the object into a dict
patched_http_route_request_dict = patched_http_route_request_instance.to_dict()
# create an instance of PatchedHTTPRouteRequest from a dict
patched_http_route_request_from_dict = PatchedHTTPRouteRequest.from_dict(patched_http_route_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


