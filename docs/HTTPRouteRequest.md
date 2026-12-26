# HTTPRouteRequest

New routes use HTTP by default. Omit enable_tls on updates to keep the current listener.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | 
**namespace** | **str** |  | [optional] 
**hostnames** | **List[str]** | List of hostnames to route (e.g., [\&quot;example.com\&quot;, \&quot;www.example.com\&quot;]) | 
**backend_service_name** | **str** | Name of the backend Kubernetes Service | 
**backend_service_port** | **int** | Port of the backend Service | 
**backend_namespace** | **str** | Namespace of the backend Service | [optional] [default to 'default']
**path_prefix** | **str** | Path prefix to match (default: /) | [optional] [default to '/']
**enable_tls** | **bool** | Attach the route to the Gateway listener named https. New clusters do not have one: add it with your own certificate first, as the cluster documentation shows. | [optional] 

## Example

```python
from pidginhost_sdk.models.http_route_request import HTTPRouteRequest

# TODO update the JSON string below
json = "{}"
# create an instance of HTTPRouteRequest from a JSON string
http_route_request_instance = HTTPRouteRequest.from_json(json)
# print the JSON string representation of the object
print(HTTPRouteRequest.to_json())

# convert the object into a dict
http_route_request_dict = http_route_request_instance.to_dict()
# create an instance of HTTPRouteRequest from a dict
http_route_request_from_dict = HTTPRouteRequest.from_dict(http_route_request_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


