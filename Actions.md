# Actions
Actions are processing commands that are executed. Actions can be used to validate a response, capture data from a response, manipulate session variables, or control script execution. 

Actions are executed in the order that they appear for the given step. If an action succeeds, then processing continues on to the next action. If the action fails, then processing is halted and an error is raised. If there are no more actions within the current step, then processing moves on to the next step in the script. 

There are two properties that can be set on any action that will modify this behavior. `on_success` and `on_failure` can specify an action or array of actions to be processed if the action was successful or failed. If the value of the `on_success` or `on_failure` property is a simple string, then it is treated as the target of a `goto` action (see below).

The typical jobs of response actions fall into the following categories:

## Response validation
Response actions can check that certain expectations about an HTTP response were met. This might be the HTTP status code, the presence or a specific value of an HTTP header, or checking the content within the body of the response. Examples of response validation actions include:

* [status](action-reference#status)
* [text](action-reference#text)
* [regex](action-reference#regex) (validation mode)
* [json](action-reference#json) (validation mode)
* [jquery](action-reference#jquery) (validation mode)
* [xpath](action-reference#xpath) (validation mode)
* [headers](action-reference#headers) (validation mode)

## Data capture
Response actions can be used to capture data from the response. Captured data is added to the current [session](sessions) for use in later requests and actions. Captured data might come from the HTTP headers or from the content body of the response.

* [body](action-reference#body)
* [regex](action-reference#regex) (capture mode)
* [json](action-reference#json) (capture mode)
* [jquery](action-reference#jquery) (capture mode)
* [xpath](action-reference#xpath) (capture mode)
* [headers](action-reference#headers) (capture mode)


## Session variable manipulation
Response actions can be used to calculate, modify, or set variables within the [session](sessions).

* [set](action-reference#set)
* [defaults](action-reference#defaults)
* [merge](action-reference#merge)
* [response_defaults](action-reference#response_defaults)
* [push](action-reference#push)
* [pop](action-reference#pop)
* [shift](action-reference#shift)
* [unshift](action-reference#unshift)
* [prompt](action-reference#prompt)
* [replace](action-reference#replace)

## Logical and conditional
Actions can be used for logical and conditional tests

* [and](action-reference#and)
* [or](action-reference#or)
* [not](action-reference#not)
* [in](action-reference#in)
* [compare](action-reference#compare) (and aliases):
    * [equals](action-reference#equals)
    * [greater_than](action-reference#greater_than)
    * [greater_than_or_equal_to](action-reference#greater_than_or_equal_to)
    * [less_than](action-reference#less_than)
    * [less_than_or_equal_to](action-reference#less_than_or_equal_to)
    * [not_equals](action-reference#not_equals))

## Script control
Actions can be used to control the flow of the script processor. Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

* [if/then/else](action-reference#ifthenelse)
* [iterate](action-reference#iterate)
* [fail](action-reference#fail)
* [noop](action-reference#noop)
* [goto](action-reference#goto)
* [delay](action-reference#delay)

## Reporting and output
Actions can deliver output to logfiles, the console (stdout), or data files.

* [print](action-reference#print)
* [log](action-reference#log)
* [csv](action-reference#csv)
* [save](action-reference#save)