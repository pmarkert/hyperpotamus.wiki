# Scripts
A hyperpotamus script contains one or more "steps". Each of these steps allows you to specify:
* the details of a single HTTP/s request
* one or more "actions" that will be applied to the response.

## Request
The request allows you to specify most relevant features of an HTTP request including:
* the url
* the request method
* authentication credentials
* standard HTTP headers (user-agent, encoding, language, etc.)
* custom HTTP headers
* cookies
* request data
** form submission
** json payload

## Response actions
Response actions are processed in the order they appear and typically fall into one of three categories:
* Response Validation
* Data-Capture
* Control commands

### Response validation