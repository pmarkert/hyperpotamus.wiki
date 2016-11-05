# Actions
Actions are processing commands that are executed. Actions can be used to validate a response, capture data from a response, manipulate session variables, or control script execution. 

Actions are executed in the order that they appear for the given step. If an action succeeds, then processing continues on to the next action. If the action fails, then processing is halted and an error is raised. If there are no more actions within the current step, then processing moves on to the next step in the script. 

There are two properties that can be set on any action that will modify this behavior. `on_success` and `on_failure` can specify an action or array of actions to be processed if the action was successful or failed. If the value of the `on_success` or `on_failure` property is a simple string, then it is treated as the target of a `goto` action (see below).

The typical jobs of response actions fall into the following categories:

## Response validation
Response actions can check that certain expectations about an HTTP response were met. This might be the HTTP status code, the presence or a specific value of an HTTP header, or checking the content within the body of the response. Examples of response validation actions include:

* [status](action-reference#status)
* [text](#text)
* [regex](#regex) (validation mode)
* [json](#json) (validation mode)
* [jquery](#jquery) (validation mode)
* [xpath](xpath) (validation mode)
* [headers](headers) (validation mode)

## Data capture
Response actions can be used to capture data from the response. Captured data is added to the current [session](sessions) for use in later requests and actions. Captured data might come from the HTTP headers or from the content body of the response.

* [body](#body)
* [regex](#regex) (capture mode)
* [json](#json) (capture mode)
* [jquery](#jquery) (capture mode)
* [xpath](#xpath) (capture mode)
* [headers](#headers) (capture mode)


## Session variable manipulation
Response actions can be used to calculate, modify, or set variables within the [session](sessions).

* [set](#set)
* [defaults](#defaults)
* [response_defaults](#response_defaults)
* [push](#push)
* [pop](#pop)
* [shift](#shift)
* [unshift](#unshift)
* [prompt](#prompt)
* [replace](#replace)

## Logical and conditional
Actions can be used for logical and conditional tests

* [and](#and)
* [or](#or)
* [not](#not)
* [in](#in)
* [compare](#compare) (and aliases):
    * [equals](#equals)
    * [greater_than](#greater_than)
    * [greater_than_or_equal_to](#greater_than_or_equal_to)
    * [less_than](#less_than)
    * [less_than_or_equal_to](#less_than_or_equal_to)
    * [not_equals](#not_equals))

## Script control
Actions can be used to control the flow of the script processor. Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

* [if/then/else](#ifthenelse)
* [iterate](#iterate)
* [fail](#fail)
* [noop](#noop)
* [goto](#goto)
* [delay](#delay)

## Reporting and output
Actions can deliver output to logfiles, the console (stdout), or data files.

* [print](#print)
* [log](#log)
* [csv](#csv)
* [save](#save)