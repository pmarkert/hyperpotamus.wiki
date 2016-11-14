# About interpolation
One of the most important features of hyperpotamus is interpolation. Interpolation provides for a simple syntax to process the replacement of name/value pairs from the [session](session). The session represents the data that has been provided to or collected throughout the processing of a script. Interpolation is the primary mechanism to interact with that data. Interpolation can be used in the right-hand side (value) of almost any element underneath a hyperpotamus action element.

As a simple example, let's say that we have a session containing the following data:
```YAML
username: pmarkert
project: hyperpotamus
```

and we want to use those values in a script:

```YAML
  - request: 
      url: http://github.com/<% username %>/<% project %>
```

The string inside of the macro delimiters is the key/value of an item in the session to be output. The engine also supports nested structures and arrays as well, so if the session data includes complex objects or arrays, the syntax works as expected, for example: `<% user.address.state %>` or `<% colors.1.hexcode %>`. 

# Pipes
Pipes are a powerful mechanism that can be used to modify the value that a macro outputs. Common uses for pipes include:

* url-encoding a value `<% order_id | urlencode %>`
* converting a value to proper-case `<% name | capcase %>`
* returning the length of a string (or array) `<% items | length %>`

Pipes can also be used to parse/format dates, perform arithmetic with numbers, access the "current" element in an array, or other manipulations. 

# Markup.js
The interpolation engine uses a customized (but there is a [pull-request](https://github.com/adammark/Markup.js/pull/57) pending :) version of [Markup.js](https://github.com/adammark/Markup.js). You can read about the processing capabilities of Markup.js on the [markup.js project home](https://github.com/adammark/Markup.js) page. Below are some of the differences in hyperpotamus.

## `<% delimiters %>`
Markup.js uses `{{ delimiters }}` to identify macros. hyperpotamus instead uses `<% delimiters %>`. This is important because the standard `{{ }}` syntax is often mis-interpreted in YAML files. 

## Literal values
Hyperpotamus allows for the initial property-path value to be replaced with a literal string value by enclosing it in either single (') or double quotes ("). Literals `<% "literal" | upcase %>` are useful for processing values with pipes.

## Object references
When a Markup.js macro is processed, the final result is normally converted to a string. Hyperpotamus adds the ability to disable that "string-ification" to return the final result as the unmodified, typed object. To indicate that an object reference is required, add a "!" after the opening delimiter such as: `<%! user.address %>`.  

## Additional pipes
Hyperpotamus also adds some additional pipes to Markup.js.

* csv_safe:
* string:
* substring:
* join_pipe:
* random:
* divided_by:
* now:
* date_format:
* utc_format:
* date_parse:
* utc_parse:
* date_add:
* date_subtract:
* boolean:
* not:
* current:
* json:
* hash:
* checksum:
* md5:
* sha1:
* urlencode:
* urldecode:
* base64encode:
* base64decode:
* resolve_url: