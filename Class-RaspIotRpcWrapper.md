This class inherits from [RaspIot class](Class-RaspIot) and is designed to wrap external http requests to RPC Cleep compatible commands but it can be used to do other things.

# Request
Only POST requests on device route / are supported.

All request content and route are passed to the `rpc_wrapper` class method.

See request content on bottle web server [documentation page](https://bottlepy.org/docs/dev/tutorial.html#request-data).

# Process
Device RPC server catches HTTP request, calls inventory function with request content and route as parameters.
Inventory who knows module which inherits from RaspIotRpcWrapper calls `wrap_request` function and returns its result.
