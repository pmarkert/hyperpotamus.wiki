# About interpolation
One of the most important features of hyperpotamus is interpolation. Interpolation provides a simple syntax to process the replacement of name/value pairs from the [session](session). The session represents any data that has been provided to or collected throughout the processing of a script. Interpolation is the primary mechanism to interact with that data. Interpolation can be used in the right-hand (value) side of almost any element/property underneath an [action element](actions).

As a simple example, let's say that we have a session containing and we want to use those values in an action:

```YAML
  - set:
      username: pmarkert
      project: hyperpotamus
  - request: 
      url: http://github.com/<% username %>/<% project %>
```

The string inside of the macro delimiters is the key/path of an item in the session to be output. The interpolation engine also supports nested structures and arrays, so if the session data includes complex objects or arrays, the syntax works as one might expect, for example: 
```YAML
- set:
   user:
     name: John Doe
     address:
       street: 123 Main St.
       street2: Apt #104
       city: Anywhere
       state: ST
       zipcode: 12345
     categories:
       - name: foo
         description: "fooey"
       - name: bar
         description: "bar-ish"
       - name: bat
         description: "batter up"

- print: State is <% user.address.state %> 
- print: Second category's description is <% user.categories.1.description %>.
```

# Pipes
Pipes are a powerful mechanism that can be used to transform/modify the value that a macro outputs. Common uses for pipes include:

* url-encoding a value `<% order_id | urlencode %>`
* converting a value to proper-case `<% name | capcase %>`
* returning the length of a string (or array) `<% items | length %>`

Pipes can be used to parse/format dates, perform arithmetic with numbers, access the "current" element in an array, or many other manipulations. For detailed information, see the [pipes](pipes) reference.

## Double-interpolation
The Markup.js engine also supports "backtick expressions". Backtick expressions allow expressions to be evaluated within expressions. This is useful for passing session context values as pipe parameters or for using value-maps from the source-data.  but one of the most common cases is to keep a mapping. Let's say you have a session that includes the following values:

```YAML
- set:
    color: red
    colors: 
      red: "#FF0000"
      green: "#00FF00"
      blue: "#0000FF"
- print: The hexcode for <% color %> is <% colors.`color` %>
```

# Markup.js
The interpolation engine uses a customized (but there is a [pull-request](https://github.com/adammark/Markup.js/pull/57) pending :) version of [Markup.js](https://github.com/adammark/Markup.js). You can read about the processing capabilities of Markup.js on the [markup.js project home](https://github.com/adammark/Markup.js) page. Below are some of the differences in hyperpotamus.

## <% delimiters %>
Markup.js uses `{{ delimiters }}` to identify macros. hyperpotamus instead uses `<% delimiters %>`. This is important because the standard `{{ }}` syntax is often mis-interpreted in YAML files. 

## Literal values
Hyperpotamus allows for the initial property-path value to be replaced with a literal string value by enclosing it in either single (') or double quotes ("). Literals `<% "literal" | upcase %>` are useful for processing values with pipes.

## Object references
When a Markup.js macro is processed, the final result is normally converted to a string. Hyperpotamus adds the ability to disable that "string-ification" to return the final result as the unmodified, typed object. To indicate that an object reference is required, add a "!" after the opening delimiter such as: `<%! user.address %>`.  