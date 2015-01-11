# Response Actions
As mentioned in [Scripting](wiki/scripting), when a step is handled by the hyperpotamus processor, the first stage is issuing the request. Once the request has been sent and the response becomes available, "response actions" are used to take action based upon the response. The typical jobs of response actions fall into the following categories: 

## Response validation
Response actions can check that certain things were true about the response. This might be the HTTP status code, it might be the value or just the presence of a particular HTTP header, or it may be checking for some content within the body of the response.

## Data capture
Response actions can be used to capture data from the response. The data might come from one or more of the HTTP headers or it might from the content body of the response.

## Script control
Response actions can also be used to control the flow of the script processor and/or modifying variables within the session. Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

# Response Action Reference
### emit

### equals
### function
### headers
### iterate
### jquery
### regex
### save
### set
### status
### text
### or
### not
