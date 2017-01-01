# Downloading binary files
When downloading binary files, there is a specific requirement documented [here](https://github.com/request/request#requestoptions-callback) that if you expect to receive binary data from a response, you should specify `encoding: null` on the request object to ensure that the response is not treated as the default 'UTF-8'. Starting with v0.28.6, as a hyperpotamus convenience, because setting `encoding: null` is not very intuitive, you can also set `binary: true` on the request object and it will have the same effect.

# Arrays-looping and iteration

# Function references in session context
If you have a function loaded into the session context, it can be referenced and invoked using an `<%! object_reference %>`.

```YAML
- function: <%! path.to.function %>

**NOTE:** You must use the normalized form with the element wrapper having a `.function` property. This is because interpolation does not happen during the normalization phase,  (there is no session context available). The engine will not know the type of object that the object reference points to and so cannot resolve the proper form.