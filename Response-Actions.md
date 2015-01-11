# Response Actions
As mentioned in [scripts](scripts), when a step is handled by the hyperpotamus processor, the first stage is issuing the request. Once the request has been sent and the response becomes available, "response actions" are used to take action based upon the response. Response actions are executed in the order that they appear for the given step. The typical jobs of response actions fall into the following categories: 

## Response validation
Response actions can check that certain things were true about the response. This might be the HTTP status code, it might be the value or just the presence of a particular HTTP header, or it may be checking for some content within the body of the response.

## Data capture
Response actions can be used to capture data from the response. Captured data is added to the current [session](session) for use in later requests and actions. Captured data might come from one or more of the HTTP headers or it from the content body of the response.

## Script control
Response actions can also be used to control the flow of the script processor and/or modifying variables within the [session](session). Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

# Response Action Reference
### emit
The emit action interpolates the given format string and raises an "emit" callback with the resulting value of the interpolation. If the emit callback is not defined in the callback options, then this action has no effect. 

NOTE: The [command-line interface](command-line-interface) will echo any emit statements to stdout (or redirect to a file if the --out parameter is specified). This can be useful if you want to build a .csv file or similar for data captured from a response.

    { emit : "Customer name is <% name %>" }
    { emit : "<%& fields|| %>" } // Pipe-delimited format for the fields array values (see [array join format directive](interpolation#array-join)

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
