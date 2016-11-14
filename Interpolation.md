# About interpolation
One of the most important features of hyperpotamus is interpolation. Interpolation provides for a simple syntax to process the replacement of name/value pairs from the [session](session). The session represents the data that has been provided to or collected throughout the processing of a script. Interpolation is the primary mechanism to interact with that data. Interpolation can be used in the right-hand side (value) of almost any element underneath a hyperpotamus action element.

As a simple example, let's say that we have a session containing the following data:
```YAML
username: pmarkert
project: hyperpotamus
```


Key control directives can be added to modify the output (for example encoding/decoding values). Many of the options in a hyperpotamus script use interpolation to allow for dynamic processing and control.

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

### : (format the current time)
The **:** format directive causes the current date/time to be output according to the specified format string. In this case, the value in "session key" does not actually represent a key in the current session, but instead represents a format-string to control the date format in the output. Date formatting is useful for generating filenames, saving the current time into a log, generating semi-random numbers (using milliseconds), and other situations.

The date formatting uses the [moment](https://github.com/moment/moment) library, so any of the format strings shown in the [date/time format reference](http://momentjs.com/docs/#/displaying/) should work.

* `<%: YYYY-MM-DD HH:mm:ss %>`
* `<%: X %>` (Unix timestamp)
* `<%: x %>` (Unix timestamp w/milliseconds)

### @ (array access)
The @ format directive causes the current element from an array value to be displayed. The key represents the key to the array. The element that is selected by the @ directive can either be specified (zero-based) by the optional parameter, or if no optional parameter is given, the "current-value" for the array will be used. The index for current-value is stored as a separate session variable under the key `arrayname.index`. If that key does not exist, the value of 0 will be assigned to that key and used for the current request. `arrayname.index` can be set manually in the session (either via javascript code, or the ['set' response action](response-actions#set). Additionally, the ['iterate' response action](response-actions#iterate) will incrementally "walk through" array indexes. If the session value referenced by the key is not an array, the value is returned as-is.

    var array = [ "zero", "one", "two" ];
    interpolate("<%@ array %>", { array : array }); // "zero"
    interpolate("<%@ array|0 %>", { array : array }); // "zero"
    interpolate("<%@ array|2 %>", { array : array }); // "two"
    interpolate("<%@ array|3 %>", { array : array }); // Error (index out of bounds)
    interpolate("<%@ array %>", { array : array, "array.index" : 1 }); // "one"
    interpolate("<%@ array %>", { array : array, "array.index" : "1" }); // "one"
    interpolate("<%@ array %>", { array : array, "array.index" : 3 }); // Error (index out of bounds)

### & (array join)
The **&** format directive causes hyperpotamus to join together all of the elements of an array with the specified delimiter. The key is the array name in the session, and the parameter is the delimiter to use. The delimiter does not have to be a single character. Because white-space is ignored in the token parser, \t, \s, and \n are available as special escape sequences. If a delimiter is not specified, "," is the default. NOTE: this does not do anything to "escape" delimiter values within the array so choose your delimiter wisely. If the session value associated with the key is not an array, the value is returned as if it were an array with a single element.

    var array = [ "one", "two" ];
    interpolate("<%& array %>", { array : array }); // "one,two"
    interpolate("<%& array|, %>", { array : array }); // "one,two"
    interpolate("<%& array|| %>", { array : array }); // "one|two"
    interpolate("<%& array|\\s %>", { array : array }); // "one two"