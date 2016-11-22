# About Actions
Actions are the processing commands that get executed by hyperpotamus. Actions can be used to make an HTTP request, validate an HTTP response, capture data, print or output data, manipulate session variables, or control script execution. It is also pretty easy to write action plugins using javascript. For more information, see [writing action plugins](writing-action-plugins).

For a given step, actions are executed in the order that they appear under the `.actions` property. If an action fails, then processing is halted and an error is raised. Conversely, when an action succeeds, processing continues with the following action until the last action in a step is completed. When there are no more actions for the current step then the step is complete and processing moves to the next step in the script.

Each action element uses a named property to identify which plugin handles the action. The name of this top-level property maps to the name of the plugin that will process the action. 

For example, the following script uses the `set`, `compare`, and the `print` actions. `equals` is an alias for the `compare` action:

```YAML
- actions:
   # using the "set" action, which accepts an object
   - set:
       question: "Is this easy?"
       answer: "yes"

   # using the "equals" alias for the "compare" action, which accepts an array of values
   - equals: [ "yes", "<% answer %>" ]

   # using the "print" action, which accepts a single value
   - print: "Q. <% question %>. The answer is <% answer %>!"
```

The specific properties/values supported for each individual action are completely dependent upon the specific plugin that processes the action. Some actions use a single property value which may be a string, a number, or an array of values. Other actions make use of nested objects with multiple properties. To understand the format of a particular action, read the documentation about that action under the [action reference](action-reference).

## Property value interpolation
Any of the values for properties of an action may contain dynamic `<% macro %>` values that will be interpolated by the hyperpotamus engine. This allows some very powerful techniques to be used with the action configuration. 

In the example above, the [interpolation](interpolation) engine will replace the `<% answer %>` and `<% question %>` macros with the proper session data values before the action is processed. The last two actions will be processed with the following the configurations: 

```YAML
   # using the "equals" alias for the "compare" action, which accepts an array of values
   - equals: [ "yes", "yes" ]

   # using the "print" action, which accepts a single value
   - print: "Q. Is this easy?. The answer is yes!"
``` 

Macro interpolation is not limited to replacing simple values, but supports some very powerful transformations known as [pipes](pipes) to further modify the value that is used. The result of macro expressions is a string(text) value. [Object references](interpolation#object-references) `<%! ... %>` can be used to provide raw/typed access to session data, such as numbers, dates, arrays, and objects in value expressions.

For more information, see [interpolation](interpolation).

### `.on_success`/`.on_failure`
*[optional]* These properties modify the control flow in a script in the event of the success or failure of an action. The value of the property can be a simple string value, an action, or an array of actions.

If the value of `on_success` or `on_failure` is a string, then it is assumed to specify the name of the next step to be executed. This will be normalized into a `goto` action by the processor. If the value is an action/array of actions, then those actions will be processed in the event of a corresponding success/failure of the containing action. If an action fails and an `on_failure` property is present, the normal error handling and reporting will be disabled and the specified actions will be executed instead. This is the primary mechanism for handling errors in hyperpotamus scripts.

```YAML
- actions:
   # This action will fail and jump to the 'report' step below
   - equals: [ true, false ]
     on_failure: report

- actions: 
   print: This step will be skipped

- name: report
  actions:
   - print: Confirmed: true does not equal false.
```

## Identifying actions
When the processor encounters an action, it uses the names of any properties to identify which plugin processes the action. If no matching plugins are found or if more than one plugin is found, then an error is raised and processing stops. This check helps prevent unexpected behavior due to the improper nesting of properties in a script.

# Standard properties
There are currently 3 standard properties that can be added to any action. `on_success`, `on_failure`, and `debugger`.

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

### `debugger`
The debugger property on an action can be set to `true` to trigger a breakpoint for debugging hyperpotamus scripts. This will cause the processor to break/pause before executing the action so that you can step into the plugin operations and inspect the logic. For information about debugging hyperpotamus scripts, see [debugging with hdb](debugging).

```YAML
- print: This will be debuggable
  debugger: true
```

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