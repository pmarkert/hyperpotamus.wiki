# Scripts
A hyperpotamus script contains one or more steps. Steps are processed in order from the top to bottom, however, [actions](../actions) can cause the processor to skip ahead, loop back to a previous step, repeat the current step, or go to the end of the script.

Each step in a hyperpotamus script allows you to specify the following properties:
* **name**: The name of the step, can be used to jump to this step from an action (*Pro-tip*: can also be used to  document the goal of your step and more easily identify the step in error messages.)
* **request**: the details of an HTTP/HTTPS request to be sent
* **actions/response**: one or more actions that will be processed after the request is processed and a response is received. (*Pro-tip*: In hyperpotamus scripts, `response` is an alias for `actions`, but looks a bit more natural when used to validate the response to a request. `actions` is typically used when there is no `request` for the step.)

## normalization
Hyperpotamus runs all input scripts through a process called [normalization](normalization). The normalization process expands shortcuts in the script, renames elements according to any aliases, adds default values for optional properties, and converts singular elements into an array of one element as appropriate. For detailed information, see [normalization](normalization).

A properly normalized script includes one top-level object that has a `.steps` property. It is very common for hyperpotamus scripts to be expressed simply as a top-level array (of steps). The normalization process takes care of re-arranging this when possible. 

```YAML
- actions:
   - {action1}
   - {action2}
```
will be normalized into the following:
```YAML
normalized: true
defaults:
  request: null
  actions:
    - status: 200
steps:
  - {action1}
  ...
  - {actionN}
```

# Steps
## name
The optional `name` property can be used to target the step for jump operations. Jump operations include `on_success` and `on_failure` properties of action elements, `iterate` actions and custom plugins. Although comments can easily be embedded in YAML scripts (but not JSON), giving your steps a name may make it easier for readers to understand the purpose of the step in your script. Certain error reporting may also reference the name of the step in the error message, making it easier to diagnose the cause of the failure.

NOTE: Step names are *not required* to be unique, however, if you intend to use the step-name as the target of a jump operation, the first step matching the name will be used.

## request
The request element is optional for any given step, however, note that some actions require a valid response and will break if executed during a step that did not have a request/response. Nevertheless, request-less steps can be useful for initializing variables, resetting state, printing items out in a loop, etc.

Hyperpotamus depends on and makes use of the excellent [request](https://github.com/request/request) module to send HTTP requests. In fact, with only a few enhancements (mentioned below), the step's request element is passed directly to that module as the "options" parameter. This means that any of the options that you can pass into the "request" module, should be supported.

I'm going to provide a small summary of the key properties for a request here, but I encourage you to dig deeper into the documentation for the [request](https://github.com/request/request) module for anything fancier.

All of the properties of the request element will be passed through the [interpolation](interpolation) process. This means that any of the properties or child properties of your request can include hyperpotamus <% %> macros to enable dynamic replacement.

The most relevant features of an HTTP request include:
* **url**: The url to be requested, including the query-string
* **method**: The HTTP method used for the request. (default is "GET")
* **auth**: Authentication credentials to be used for the request. By default credentials will be sent on the initial request. If you wish to force the normal try/401 Unauthorized/re-try sequence, you can add the flag "sendImmediately: false".
```yaml
    auth:
      username: <% username %>
      password: <% password %>
```
* HTTP headers including standard headers like user-agent, encoding, language as well as custom headers.
* HTTP cookies
* Request data (url-encoded forms or json)

### Example
```yaml
request:
 url: "http://localhost/get_url?param=key"
 headers: 
   user-agent: Hyperpotamus 1.0
   accept-language: en-US
   X-Custom-Header: 42
```

### Socks Proxy
One enhancement to the standard options supported by the request module, you can add a "socks" property to your request to support tunneling through a SOCKS proxy. This is accomplished through use of the [socks5-http-client](https://www.npmjs.com/package/socks5-http-client). 

```yaml
      socks:
        socksHost : localhost
        socksPort : 5679
```

NOTE: I have not yet added support for socks5-https-client, but that should be a relatively straight-forward enhancement if anyone has a need for this, let me know with an issue request. Although I have not tried it myself, it seems like [Tor](https://www.torproject.org/) support should be achievable through that as well.

## response
### structure and shortcuts
The response element currently only has a single property, which is an `actions` array. As a convenience/shortcut, if your step has an `actions` element, it will be properly normalized into a `response` element with an actions property. The `actions` property is an array of action elements, however, as another convenience/shortcut, if the element is a single element and not an array, it will be converted into an array with one element.

These steps are all equivalent to each other:
```yaml
# Fully normalized
- request: ---
  response:
    actions:
      - action
# Single action instead of an array    
- request: ---
  response:
    actions:
      action
# Eliding the response parent
- request: ---
  actions:
   - action
# Eliding the response and single element
- request: ---
   actions:
     action
```
Response actions are processed in the order they appear and typically serve one or more of the following purposes:
* Response Validation
* Data-Capture
* Script Control

Typically if an action succeeds, processing continues with the following action (unless the action specifically requests a jump operation). If the action succeeds, then an error is raised and reported. Each response action supports two standard properties: `on_success` and `on_failure`. These properties specify the name of the next step to be executed in the event of success/failure for the action, overriding the default continue/abort behavior. The special keyword "END" can also be specified to cause script execution to immediately complete.

See the wiki-page about for more information about the specific [response actions](Response-Actions) that are included with hyperpotamus.