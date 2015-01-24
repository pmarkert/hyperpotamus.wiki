# Scripts
A hyperpotamus script contains one or more "steps". Typically steps are processed sequentially from the top of your script to the bottom, however, [response actions](#response-actions) can cause the processor to jump to another spot in the script, or to the end of the script, if desired. 

Each step in a hyperpotamus script allows you to specify the following properties:
* name: [optional] can be used to target the step for jump operations (or as a simple documentation/comment)
* request: [optional] the details of an HTTP/HTTPS request
* actions (or response): [optional] one or more "actions" that will be applied to the response. "response" is an alias for "actions".

Hyperpotamus runs all input scripts through a process called [normalization](normalization). The normalization process expands shortcuts in the script and wraps singular elements into an arrays when appropriate. 

The root element of a normalized hyperpotamus script has an array property called "steps".
```yaml
steps:
  - <step 1>
  - <step 2>
```

## Request
Hyperpotamus depends on and makes use of the excellent [request](https://github.com/request/request) module. In fact, with only a few exceptions, the step's request is passed directly to that module, so pretty much any options that you can do with the "request" module, hyperpotamus will support. 

The request allows you to specify most relevant features of an HTTP request including:
* the url (including querystring)
* the HTTP method
* authentication credentials
* standard HTTP headers (i.e. user-agent, encoding, language, etc.)
* custom HTTP headers
* cookies
* request data (form or json)

###Example
      request: {
        url : "http://localhost/get_url?param=key"
        headers : {
           "user-agent": "Hyperpotamus 1.0"
           "accept-language": "en-US"
           "X-Custom-Header": "42"
        }
      }

In addition to the standard options supported by the request module, you can add a "socks" option to your request to support tunneling.

    { socks : { socksHost : "localhost", socksPort : 5679 } }

## Response actions
Response actions are processed in the order they appear and typically serve one or more of the following purposes:
* Response Validation
* Data-Capture
* Script Control

There is a whole page about [response actions](Response-Actions), but in summary:

## Specifying a script
Scripts either can be loaded/deserialized from [YAML](http://www.yaml.org/) or JSON files, or alternatively, you can create Javascript objects. Hyperpotamus has some convenience methods to make it easier to handle the deserialization and processing in a single step, but you can separate the two when needed.