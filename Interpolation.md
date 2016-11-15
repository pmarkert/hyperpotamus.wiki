# About interpolation
One of the most important features of hyperpotamus is interpolation. Interpolation provides a simple syntax to process the replacement of name/value pairs from the [session](session). The session represents any data that has been provided to or collected throughout the processing of a script. Interpolation is the primary mechanism to interact with that data. Interpolation can be used in the right-hand side (value) of almost any element/property underneath an [action element](actions).

As a simple example, let's say that we have a session containing the following data:
```YAML
project: hyperpotamus
user:
  username: pmarkert
  favorite_colors: 
    - name: red
      hexcode: "#FF0000"
    - name: green
      hexcode: "#00FF00"
    - name: blue
      hexcode: "#0000FF"
  address:
    street: 123 Main St.
    street2: Apt #104
    city: Anywhere
    state: ST
    zipcode: 12345
```

and we want to use those values in an action:

```YAML
  - request: 
      url: http://github.com/<% user.username %>/<% project %>
```

The string inside of the macro delimiters is the key/path of an item in the session to be output. The interpolation engine also supports nested structures and arrays, so if the session data includes complex objects or arrays, the syntax works as one might expect, for example: `<% user.address.state %>` or `<% user.favorite_colors.1.hexcode %>`. 

## Double-interpolation
The Markup.js engine also supports "backtick expressions". Backtick expressions allow the use of expressions to be evaluated within expressions, usually as arguments to pipes. There are lots of ways that this can be used in hyperpotamus scripts, but one of the most common cases is to keep a mapping. Let's say you have a session that includes the following values:
```YAML
 colors: 
   - red: "#FF0000"
   - green: "#00FF00"
   - blue: "#0000FF"
```

If you have a script that needs to use one of the mapped values:
```YAML
- set:
    color: red
- print: The hexcode for <% color %> is <% colors.`color` %>
```

# Pipes
Pipes are a powerful mechanism that can be used to modify the value that a macro outputs. Common uses for pipes include:

* url-encoding a value `<% order_id | urlencode %>`
* converting a value to proper-case `<% name | capcase %>`
* returning the length of a string (or array) `<% items | length %>`

Pipes can also be used to parse/format dates, perform arithmetic with numbers, access the "current" element in an array, or other manipulations. 

# Markup.js
The interpolation engine uses a customized (but there is a [pull-request](https://github.com/adammark/Markup.js/pull/57) pending :) version of [Markup.js](https://github.com/adammark/Markup.js). You can read about the processing capabilities of Markup.js on the [markup.js project home](https://github.com/adammark/Markup.js) page. Below are some of the differences in hyperpotamus.

## <% delimiters %>
Markup.js uses `{{ delimiters }}` to identify macros. hyperpotamus instead uses `<% delimiters %>`. This is important because the standard `{{ }}` syntax is often mis-interpreted in YAML files. 

## Literal values
Hyperpotamus allows for the initial property-path value to be replaced with a literal string value by enclosing it in either single (') or double quotes ("). Literals `<% "literal" | upcase %>` are useful for processing values with pipes.

## Object references
When a Markup.js macro is processed, the final result is normally converted to a string. Hyperpotamus adds the ability to disable that "string-ification" to return the final result as the unmodified, typed object. To indicate that an object reference is required, add a "!" after the opening delimiter such as: `<%! user.address %>`.  

## Additional pipes
Hyperpotamus also adds some additional pipes to Markup.js.

* optional: If the property/path does not exist, instead of throwing an error, returns the replacement value. `<% missing_key | optional,N/A %>`
* current: Returns the current value in the specified array. The current value starts as the first value within the array and every time the `iterate` action is called on the array, the index is incremented until the end is reached. `<% order_ids | current %>`
* json: Formats the object or value as a JSON string. `<% address | json %>`
* csv_safe: If the value includes a `,`, the value will be surrounded with `"` double-quotation marks. If the value contains double-quotation marks, they will be escaped as `\"`.
* substr: Returns the substring of the value from the starting index for the specified length. <% `tomfoolery` | substr,3,3 %>`
* substring: Returns the substring of the value between the specified start and end indexes. <% `tomfoolery` | substring,3,6 %>`
* random: If the value is an array, the `| random` pipe will select a random value from the array. If the value is a number, or a range of numbers, `| random` will pick a random number from 0-MAX or from MIN-MAX. `<% order_ids | random %>` or `<% "6" | random %>` or `<% "5-10" | random %>`
* now: outputs the current date/time as a value, ignoring any input values. `<% | now %>`. This is one case where no value or literal needs to be passed in before the first pipe character.
* string: Coerces the value to a string. `<% user.is_married | string %>`
* join_pipe: Concatenates all values in the array using the pipe `|` character as a delimiter. Because the pipe character has special meaning to Markup.js, the syntax to use a pipe character as a parameter to a regular `| join` pipe is very difficult. `<% values | join_pipe %>`.
* divided_by: Divides one value by another, returning the un-rounded value. `<% requests_per_minute | divided_by,60 %>`
* date_format: Formats the given date according to the specified format in the local timezone. `<% | now | date_format,YYYY-MM-DD %>`
* utc_format: Formats the given date according to the specified format in UTC. `<% | now | date_format,YYYY-MM-DD %>`
* date_parse: Parses the date according to the specified format, assuming local timezone. `<% created_at | date_parse,YYYY-MM-DD HH:mm:ss %>`
* utc_parse: Parses the date according to the specified format, assuming UTC. `<% created_at | utc_parse,YYYY-MM-DD HH:mm:ss %>`
* date_add: Adds the specified number of intervals to the date. `<% created_at | date_add,minute,30 %>
* date_subtract: Subtracts the specified number of intervals to the date. `<% created_at | date_add,minute,30 %>
* boolean: Coerces/parses the specified value to a boolean. `<% "true" | boolean %>`
* not: Inverts the value of a test.
* hash: Calculates the checksum of the value according to the specified algorithm. `<% customer_id | hash,MD5 %>`
* checksum:
* md5:
* sha1:
* urlencode:
* urldecode:
* base64encode:
* base64decode:
* resolve_url: