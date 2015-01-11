# Format string interpolation
One interesting feature of hyperpotamus is the string formatting/interpolation engine. The goal is to allow an EJS-like syntax for string replacements of name/value pairs from the session. Key control directives can be added to modify the output (for example encoding/decoding values). Many of the options in a hyperpotamus script use interpolation to allow for dynamic processing and control.

## Format
**NOTE:** I am currently considering some modifications to this interpolation syntax to allow for more powerful constructs and a pluggable architecture. For now, however, here are the current options:

The general format for an interpolation token is:
 `<%` `[Format directives]` `session key` `|optional parameters` `%>`

## Format directives 
Format directives are used to control the output of the interpolation. Multiple format directives can sometimes be combined, however, some directives cause all other directives to be ignore.

The following are the currently supported format directives:

### + (url encoding)
The **+** format directive causes the output to be url encoded. This makes the interpolated values safe to use in query strings, form-post data, filenames, and other situations where special characters might cause a problem. Multiple **+**'s can be used to cause multiple levels of encoding (**++** for double encoding, etc.).

    { request: { url : "https://www.google.com/#q=<%+ search_query %>" } }

### - (url decoding)
**-** is just like **+**, except that it specifies url-decoding. Multiple **-**'s can appear. If **+** and **-** both appear, they cancel each other out one for one, so a format directive of **++-** would be the same as **+**

### ? (optional)
Typically, when an interpolation string requests the value of a key, it is an error if the given key does not exist in the session. Adding a **?** format directive will allow missing values. If a parameter value is specified, that value is used as the default, in the case that the key was not present in the session.

    var session = { required_value : "yes" };
    var session2 = { optional_value : "hello" };
    interpolate("<% required_value %>", session); // "yes"
    interpolate("<% required_value %>", session2); // Error
    interpolate("<%? optional_value %>", session); // ""
    interpolate("<%? optional_value %>", session2); // "hello"
    interpolate("<%? optional_value|DEFAULT %>", session); // "DEFAULT"
    interpolate("<%? optional_value|DEFAULT %>", session2); // "hello"
