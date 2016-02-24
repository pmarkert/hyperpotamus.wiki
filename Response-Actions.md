# Response Actions
Response actions are processing items that are executed after the request-phase of a step. Actions can be used to validate the response, capture data from the response, manipulate session variables, or control script execution. Response actions are typically executed in the order that they appear for the given step. If a step succeeds, then processing continues on to the next action, or to the next step if it was the last action in the step. If a step fails, then processing an error is raised and processing stops. There are two properties that can be set on any action that will modify this behavior. `on_success` can specify the name of a step to jump to if the action was successful. Similarly, `on_failure` can be used to specify the name of a step to jump to if the action failed. 

The typical jobs of response actions fall into the following categories:

## Response validation
Response actions can check that certain expectations about the response were met. This might be the HTTP status code, it might be the presence or a specific value of an HTTP header, or it may be checking the content within the body of the response.

## Data capture
Response actions can be used to capture data from the response. Captured data is added to the current [session](sessions) for use in later requests and actions. Captured data might come from one or more of the HTTP headers or it from the content body of the response.

## Session variable manipulation
Response actions can be used to calculate, modify, or set variables within the [session](sessions).

## Script control
Response actions can also be used to control the flow of the script processor. Examples of control actions include setting a session variable to a specified value, iterating one or more requests across an array, saving the contents of a file, emitting some text for output/capture, or other miscellaneous actions.

# Response Action Reference
### and
Used to logically combine an array of actions with a common success/failure delegation or nested with other boolean operators.

```yaml
- and:
  - action1
  - action2
  ...
  - actionN
```

### body
Captures the textual body of an HTTP response into the specified variable name. Can be used to capture the body text for output or manipulation via script.
```yaml
- body: variable_name
```

### compare/equals
Compares elements in an array based upon the specified operator. The default operator is "=".  `equals` is an alias for `compare` but forces the operator to "=".

Each element in the array is compared to the previous element, if any comparison fails, then the action fails.

Valid operators are
* =, ==, === (all are equivalent)
* <
* >
* <=
* >=
* <>, !=, !==

Examples:

```
- equals: [ item1, item2 ]
```

```
- compare: [ item1, ... itemn ]
  operator: ">="
```

```
# Can have as many elements as you wish.
- equals: 
   - "Phillip"
   - <% name %>
   - <% confirm_name %>
```

```
# Equivalent, but with named fields for clarity
equals: 
  expected: "Phillip"
  actual : <% name %>
```

NOTE: While the object syntax works for comparison, all properties on the object will be comparison targets, the ordering of fields in javascript is not guaranteed. Because of this, the only operator that can reasonably be used with an object comparison syntax is the equality operator. hyperpotamus does not currently enforce this limitation.

### defaults
Allows you to specify values to be assigned to one or more variables, if the variable does not already have an assigned value. This is particularly useful to set default values in your script that can be overridden by passing in a specific value.

```
- defaults:
   var1: value1
   var2: value2
```

### delay
Causes the script to sleep for the specified number of milliseconds. The value should be a number or a numeric string value. As always, the value will be interpolated, so dynamic values can be used. This can also be combined with the random interpolation operator to select a random length of time to delay (useful for simulating user think-times).

```
- delay: 300
- delay: <% delay_value %> # delay_value
- delay: <%$ 3000-5000 %> # Random delay between 3000 and 5000 milliseconds
- delay: <%$ 400 %> # Random delay between 1-400 milliseconds
```

### emit
The emit action is like a print or echo statement. 

```
- emit: Hello world!
- emit: Hello <% name %>, today is <% day_of_week %>.
- emit: <% name %>,<% date %>,<% count %>
```

By default, the hyperpotamus command-line application echoes emit statements to stdout. If the --out command-line parameter is used to specify a filename, then the emit statements will be written to the specified file instead. 

NOTE: Custom applications that use hyperpotamus as a library can listen for emit events on the processor and collect the data. There is actually a separate "channel" property on emit events that can be specified in the action. When the emit callback event is passed, the value of the channel is passed as an additional parameter. This can allow for separate output streams for different purposes (i.e. errors, messages, and report values).

### fail
The fail action causes an error to be thrown with a specific message. This is most useful when combined with if/on_success/on_failure or other conditional branching statements.
```
- fail: Your request failed with error message: <% error %>
```

NOTE: a literal boolean "false" value for an action will be normalized (converted) into a fail action with a default message. This may be of limited use, but the hyperpotamus unit tests for the boolean operators make use of this for validation. 
```
- false # Will be converted to "- fail: Explicit false"
```

### function
The function action allows you to run a custom function. The custom function can capture data, run complex validations, or modify other aspects of the current transaction. The parameters to the custom function include:

* action : A reference to the current action element
* context : An object containing the http response, body, buffer, and session objects.
* callback : A callback(error) handler to indicate completion of the function. 

    {
      custom_function : function(action, context, callback) {
        if(!context.body) 
          return callback("Body was blank or missing");
        else
          callback();
      })
    }

There is a shortcut syntax for this action. You may pass the function directly as the element without the { custom_function: ... } wrapper and the [normalization](normalizer) will automatically add a wrapper. 

**NOTE:** It is certainly possible to load custom functions from YAML files, however, the default behavior of hyperpotamus disallows this because of the unsafe nature of running untrusted scripts. The hyperpotamus loader exposes a second method to load allow for the loading of potentially unsafe YAML. To load YAML files that contain functions or true RegExp objects, you cannot call the default `hyperpotamus.yaml.file` or `hyperpotamus.yaml.text` convenience methods. Instead you must use the hyperpotamus [loader](loader) class directly and call the `load.unsafe_yaml.text(string)` or `load.unsafe_yaml.file(filename, callback)` methods to allow the script to be deserialized. The deserialized script can then be passed to the `hyperpotamus.process(script, session, callback)` method.

### goto

### headers
The headers action allows you to validate content in HTTP response headers.

    { headers : { user-agent : /Mozilla/, "accept-language" : "en-US" } }

### if

### increment

### iterate
The iterate action takes a array name session key (or an array of session key array names) and increments the "array.index" value, thereby advancing the "current index" on the array. 

    { iterate : users, next : "login" }
    { iterate : [ users, passwords ], next : "login" }

As long as there are more elements in all of the arrays being iterated, the current indexes for each array will be incremented and processing will continue with the step named in the "next" property. If no "next" property exists, the current step will be repeated. Once any of the arrays have been exhausted, the "array.index" property for that array will be removed from the session, but processing will fall through to the next line in the script (sequentially). If there is no "array.index" property in the session, a new one will be created with the value of 0. (Well, actually a value of 1, after iteration, since a missing value indicates that the current index was previously 0 and is now to be incremented by 1).

Iteration can be combined with the [array access format specifier](interpolation#-array-access) to loop in your script through all of the items in an array.

    var session = { product_id : [ '123', '456' ] };
    var script = { 
       request: { url : http://www.somesite.com/product_description?product_id=<%@+ product_id %> },
       response: { iterate: "product_id" }
    };
    hyperpotamus.process(script, session, ...) // Will cause both product pages to get visited.

Notice the combined use of the array_access format specifier and the iterate action to execute the request once for each item in the array.

### jquery
The jquery action will execute a JQuery selector against the page contents, and for each matching element, capture one or more session items. The keys of the "capture" property-map are used to indicate to which session key you are capturing. The value of the capture keys can be either "@attribute", "text", "innerHTML", and "outerHTML". "html" is an alias for "outerHTML". If the value is a single element in an array, then all matched values will be captured into an array. If the value is not enclosed in an array, then only the last matching item on the page is captured. 

    { jquery: "table.main td:nth-of-type(2) a", capture: { href : [ "@href" ], text : [ "text" ], html : "outerHTML" };

If this action were processed against a page that had three matches, the resulting href and text properties would have 3 elements, but the "html" element would only have the last matching element (because it is not surrounded with the '[ ]').

### json

### md5

### moment

### noop

### not
Used to negate the validity of a nested action

    { not : { status : 500 } }

### or
Can be used to allow success and progress if any of the nested actions are successful.

    { or : [ { status : 302 }, { status : 200 } ] };

### prompt

### regex
See [named-regex](https://github.com/cho45/named-regexp.js) for an example. The regex action will either validate that a response matches a given pattern or, if the pattern contains named groups, will also capture values into the sessions with keys named after the groups. 

    { regex : "/Welcome, (:<name>\w+)\." }

NOTE: As a shortcut, a RegExp object can also be passed directly instead of an object. If the action is a literal string that starts and ends with "/" characters, it will also be interpreted as a regex.

(TODO - discuss array/multi capture, "string-regex" and true-regex syntaxes. Might be a bug in multi-match captures for regex right now).

### replace

### save
Causes the downloaded contents for the response to be saved to the file. NOTE: There is currently an unfinished "bug" such that the file path must include at least one level of folder in the path.

    { save : "/output/<% name %>_<%: x %>.pdf" } Save to output/name_timestamp.pdf

### set
Sets the value of a session key to another value. Each key will be assigned the specified value (after interpolation). TODO - This might also be used to manually set the current array index, but I don't think the "." syntax is working yet for these operations.

   { set : { key1 : "<%= other_key %>", created_date : "<%: YYYY-MM-ddTHH:mm:ss %>" } }

### status
Verifies that the HTTP status code matches the expected value. If no response actions are specified for a step, the default validation rule is:

    { status : 200 }

### tally

### text
Ensures that the specified text (after interpolation) shows up in the response.

    { text : "Hello, <% name %>" }

### xpath