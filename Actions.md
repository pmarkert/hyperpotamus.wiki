# About Actions
Actions are the processing commands that get executed by hyperpotamus. Actions can be used to make an HTTP request, validate an HTTP response, capture data, print or output data, manipulate session variables, or control script execution. It is also pretty easy to write your own action plugins. For more information, see [writing action plugins](writing-action-plugins).

Actions are executed in the order that they appear for a given step. If the action fails, then processing is halted and an error is raised. If an action succeeds, then processing continues on with the next action. If there are no more actions for the current step then the step is complete and processing moves to the next step in the script. 

Each action element in a script requires a top-level property to identify which plugin handles the action. The name of this top-level property maps to the name of the action that will process the action. 

```YAML
- actions:
   # using the "set" action, which accepts an object
   - set:
       question: "Is this easy?"
       answer: "yes"

   # using the "equals" action, which accepts an array of values
   - equals: [ "yes", "<% answer %>" ]

   # using the "print" action, which accepts a single value
   - print: "Q. <% question %>. The answer is <% answer %>!"
```

When the processor encounters an action, it uses the top-level property name(s) to find the correct plugin to process the action. If no matching plugins are found or if more than one plugin is found, then an error is raised and processing stops. This check helps prevent unexpected behavior due to the improper nesting of properties in a script.

In general, all of the data for an action is nested underneath the named action's property. There are a few notable exceptions to this rule for the sake of keeping simplified syntax [if(then/else)](action-reference#ifthenelse), [request(response)](action-reference#requestresponse), [function(imports)](action-reference#function), [iterate(next)](action-reference#iterate). 

## Value interpolation
Any of the properties of an action may contain dynamic macro values that will be interpolated before the action is processed. This allows for very powerful manipulation of the action configuration. In the examples above, the <% answer %> and <% question %> macros are examples of interpolated values. The processor will replace those macros with the proper session data before the action is executed. For more information, see [interpolation](interpolation).

# Special properties
There are currently 3 special properties that can be added to any action. `on_success`, `on_failure`, and `debugger`.

## `on_success` and `on_failure`
These properties can be set on any action to modify the processing flow. Each of these properties can specify an action or an array of actions to be processed if the parent action was successful or not. If the `on_failure` property is used and the action fails, the normal error handling is suspended and the `on_error` actions are processed instead. 

NOTE: As a special case, if the value of the `on_success` or `on_failure` property is a string, then it will be normalized into a `goto` action and the processor will jump to the named step or special target (END, NEXT, SELF).

```YAML
- action_name:
    # ...
  on_success:
    - print: it worked, now let's keep going
  on_failure: END # If it fails, let's just silently quit
```

## `debugger: true`
Sometimes you need to debug hyperpotamus scripts. You can run hyperpotamus with the node.js debugger and step through the code, however, there can be a *lot* of steps to get to the right spot to troubleshoot your specific action. As a convenience, if the `debugger` property of any action is set to true, then a breakpoint will be hit just before that action is processed. For more information about debugging hyperpotamus scripts with the `hdb` command-line utility, see [Debugging](debugging).

# Types of actions
Actions usually fall into one of the following categories:

## Session variable manipulation
Actions can be used to calculate, modify, or set variables within the [session](sessions).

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

## Script control
Actions can be used to control the flow of the script processor. Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

* [if/then/else](action-reference#ifthenelse)
* [iterate](action-reference#iterate)
* [fail](action-reference#fail)
* [noop](action-reference#noop)
* [goto](action-reference#goto)
* [delay](action-reference#delay)

## Logical and conditional
Actions can be used for logical and conditional tests within a script.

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

## Reporting and output
Actions can deliver output to logfiles, the console (stdout), or data files.

* [print](action-reference#print)
* [log](action-reference#log)
* [csv](action-reference#csv)
* [save](action-reference#save)

## Sending requests
The `request` action sends an HTTP request.
* [request](action-reference#request)

## Validating responses
The `response` property of the `request` action allows other actions to be performed on the response that was received. Actions can check that certain expectations about an HTTP response were met such as the HTTP status code, the presence or a specific value of an HTTP header, or checking the content within the body of the response. Examples of response validation actions include:

* [status](action-reference#status)
* [text](action-reference#text)
* [regex](action-reference#regex) (validation mode)
* [json](action-reference#json) (validation mode)
* [jquery](action-reference#jquery) (validation mode)
* [xpath](action-reference#xpath) (validation mode)
* [headers](action-reference#headers) (validation mode)

## Data capture
Actions can also be used to capture data from the responses. Captured data is added to the current [session](sessions) for use in later requests and actions. Captured data might come from the HTTP headers or from the content body of the response.

* [body](action-reference#body)
* [headers](action-reference#headers) (capture mode)
* [regex](action-reference#regex) (capture mode)
* [json](action-reference#json) (capture mode)
* [jquery](action-reference#jquery) (capture mode)
* [xpath](action-reference#xpath) (capture mode)