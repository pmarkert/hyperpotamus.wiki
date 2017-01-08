This section contains information about specific error messages shown by hyperpotamus.

# MissingKeyError
## Description
This error occurs when you have an interpolation macro that uses a non-existent session key. For example, let's say you have a session with the following data in it:

```YAML
foo: bar
```

and you use the macro <% baz %>. A MissingKeyError will be raised. 

## Resolution
1. You can make the `optional` pipe after the field name to replace the macro with a blank or default value.
```YAML
- print: <% foo | optional %>
- print: <% foo | optional,bat %>
```
will print a blank line and then "bat".
