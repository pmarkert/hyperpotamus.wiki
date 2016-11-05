You can write or include additional action plugins expanding hyperpotamus' capabilities. Plugins are written in javascript and must be a node.js module that exports the following interface:

# process = function(context, [callback])
## [required]
This is the main function that will be called to process an action. 

The context object represents the current session state, hyperpotamus options and other utility methods for your action to interact with. 

The `this` context for the function invocation will be bound to the action element to be processed. 

If your function takes 2 parameters, then it will be invoked synchronously. The second parameter is a callback and should invoked with an error object if the action is considered unsuccessful (or null-ish for success). 

# normalize = function(action, normalizer)
## [optional]

# safe = true
## [optional, but defaults to false]
If a plugin indicates that it is "safe", then it means that the plugin should be trusted as something that cannot harm the host system. (I.e. no file-system access, process execution or privilege elevation). There is no enforcement for this value, but if when running hyperpotamus the container can specify whether unsafe plugins are allowed or not.

# manual_interpolation = true
## [optional, but defaults to false]
If this is set to true, then property values for the action will not be pre-processed before invoking the process() function. Your action will need to use the context object to interpolate any values that you intend to use.

# Writing your own action plugins
Because the top-level property names are used to identify which action should do the processing, all of the data needed to configure an action should be nested underneath the named action's property to avoid accidentally matching with another plugin.