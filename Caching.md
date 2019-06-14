## What is Caching?
* Caching is the process in which server response is stored so that a cached copy can be used when required and there is no need of generating the same response again. This process not only reduces the server load but in turn increase the scalability and performance of the server. Only the client is able to cache the response and that too for a limited period of time.

* Mentioned below are the header of the resources and their brief description so that they can be identified for the caching process:
* Time and Date of resource creation
* Time and date of resource modification that usually stores the last detail.
* Cache control header
* Time and date at which the cached resource will expire.
* The age which determines the time from when the resource has been fetched.

## Explain Cache-control header.
* A standard Cache control header can help in attaining cache ability. Enlisted below is the brief description of various cache control header:
1. Public: Resources that are marked as the public can be cached by any intermediate components between the client and server.
2. Private: Resources that are marked as private can only be cached by the client.
3. No cache means that particular resource cannot be cached and thus the whole process is stopped.