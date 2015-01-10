# Scripts
A hyperpotamus script contains one or more "steps". Typically steps are processed sequentially from the top of your script to the bottom, however, [response actions](#response-actions) can cause the processor to jump to another spot in the script, or to the end of the script, if desired. 

Each step in a hyperpotamus script allows you to specify:
* the details of a single HTTP/s request
* one or more "actions" that will be applied to the response.

## Request
Hyperpotamus depends on and makes use of the excellent [request](https://github.com/request/request) module. In fact, with only a few exceptions, the step's request is passed directly to that module, so pretty much any options that you can do with the "request" module, hyperpotamus will support. 

The request allows you to specify most relevant features of an HTTP request including:
* the url (including querystring)
* the HTTP method
* authentication credentials
* standard HTTP headers (i.e. user-agent, encoding, language, etc.)
* custom HTTP headers
* cookies
* request data
  * form submission
  * json payload

In addition to the standard options supported by the request module, you can add a "socks" option to your request to support tunneling.

    { socks : { socksHost : "localhost", socksPort : 5679 } }

## Response actions
Response actions are processed in the order they appear and typically serve three purposes:
* Response Validation
* Data-Capture
* Script Control

There is a whole page about [response actions](wiki/response-actions), but in summary:

### Response validation
Response validation actions check that certain things were true about the response. This might be the HTTP status code, it might be the value or presence of a particular header, or some text within the body.

### Data capture
Data Capture actions extract data from the response. The data might come from HTTP headers or from the content of the response.

### Script control
Script control actions might set a specific session variable, iterate across an array, save a file, emit some text, or other miscellaneous actions.

## Specifying a script
Scripts either can be loaded/deserialized from [YAML](http://www.yaml.org/) or JSON files, or alternatively, you can create Javascript objects. Hyperpotamus has some convenience methods to make it easier to handle the deserialization and processing in a single step, but you can separate the two when needed.