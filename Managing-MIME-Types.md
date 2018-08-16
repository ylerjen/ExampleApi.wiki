# What are MIME-Types
A MIME-Type is a standardized way to describe the type of a document. In the API context, it allow the client and the server to know what type of data is passed. [See MIME Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types).
Each MIME-type define at least the format of the object (e.g. ```application/json```, ```application/xml```) but can go deeper and define also the object itself (e.g. with vendor content type : ```vnd.user+json```, ```vnd.businesserror+xml```).

# Request body type
The request body is described by the ```Content-Type``` http-header (e.g. ```Content-Type : application/json```). This header will inform the server that the passed body object is in the given format, here JSON.

# Desired Response body type
When we call a webservice (and if the api supports it), we can ask for a specific response MIME-Type. The desired response body is defined with the ```Accept``` Http-Header.
For example, if an API is able to respond either with the xml format or the json format, you can select the json from the request with the header ```Accept : application/json```.
If the requested MIME-Type is not supported by the API, you'll get a ```406 Not Acceptable``` status code.

## Configure Accept Header
In the ```startup.cs``` file of your dotnet core api, search for the ```public void ConfigureServices(IServiceCollection services)``` method and customize the MVC service config like following :
```
services.AddMvc(setupAction => setupAction.ReturnHttpNotAcceptable = true; );
```

# Response body type
// TODO