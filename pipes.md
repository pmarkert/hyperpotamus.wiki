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