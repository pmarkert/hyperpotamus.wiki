![Hyperpotamus yellow-belt](https://github.com/pmarkert/hyperpotamus/blob/master/docs/images/hyperpotamus_yellow.png)

To achieve the yellow-belt certification, you should be able to:

- Understand the overall structure of a hyperpotamus script
    - Describe the high-level structure of a script
    - Describe the purpose and structure of a step
    - Describe the purpose and structure of an action
    - List the standard/common properties of actions
    - Understand the purpose of the normalization process
    - Describe and be able to use script structure shortcuts
- Understand and use basic session variables
    - Be able to use `<% macros %>` in action properties
    - Understand the `--qs` command-line option for passing in session data
    - Use the `set` action
        - to set a session value to a concatenated value using a `<% macro %>`
        - to create an object/array in the session
    - Use the `defaults` action to allow overridable properties
- Go deeper with the `request` action by understanding basic request properties
    - Be able to set a dynamic url using `<% macros %>`
    - Set the request method/verb
    - Submit a form POST request, including dynamic `<% macros %>`.
    - Submit a JSON POST request, including dynamic `<% macros %>`.
- Understand and explain response validation
    - Be able to use the `regex` action to match response text
    - Be able to use the `headers` action to do
        - text validation against a header value
        - regex validation/capture against a header value
    - Be able to use the `save` action
        - to save text files to disk
        - to save binary files to disk

## Resources:
* [Scripts](Scripts)
* [Normalization](Normalization)
* [Actions](Actions)
* [Interpolation](Interpolation)
* [Requests](Requests)
* [Sessions](Sessions#pre-loading-session-data)
* [Action-Reference: regex action](action-reference#regex)
* [Action-Reference: headers action](action-reference#headers)
* [Action-Reference: save action](action-reference#save)
* [Tips: Downloading binary files](tips#downloading-binary-files)

## Next:
[Orange-belt](Orange-belt)

## Previous:
[White-belt](White-belt)