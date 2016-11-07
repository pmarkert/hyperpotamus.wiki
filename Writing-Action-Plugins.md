You can write or include additional action plugins to expand hyperpotamus' processing capabilities. Plugins are written in javascript and written as node.js modules that export the following interface:

# function process(context, [callback])
This is the main function called by hyperpotamus to process actions. This is the only required aspect of the plugin interface. 

**Parameters:**
*context*: The hyperpotamus context object contains the current session state, currently active hyperpotamus options, emit event handlers, and other utility methods for your action to interact with. For more information, see 

*callback*: [optional] The callback method to be invoked if your action should be invoked asynchronously. The only parameter to the callback is an error object (or null/void to indicate success). If a plugin's `process()` function only accepts 1 parameter, then it will be invoked synchronously and the error object should be the return value of the function.

When the `process()` function is invoked, the `this` context will be bound to the action element to be processed. This is the primary mechanism for a script to pass parameters and configure the action.

As an example, let's make a plugin that replaces the first occurrence of one string within another and assigns the result to a new session variable. For the action's interface, let's use the keys to assign the results (the target session property) as the child-property names of the top-level action property. Each of those targets will contain 3 properties, value (the string to be searched), match (the value to search for), and replacement (what will be substituted). We would be able to use our new action in a script like so:
```YAML
- replace:
    poem: 
      value: It only rains in Spain.
      match: rain
      replacement: snow
    rick:
      value: Never gonna give you up
      match: give you up
      replace: let you down
```

In this case, the `process()` method might look like the following:

```javascript
module.exports.process = function(context) {
   for(var key in this.replace) {
      var element = this.replace[key];
      context.session[key] = element.value.replace(element.match, element.replacement);
   }
}
```

# function normalize(action, [normalizer])
If your plugin contains a `normalize()` function, then it will be given the opportunity to inspect and potentially modify/rewrite all actions before they are processed by hyperpotamus. The first parameter to the function is the action element to be analyzed. The second (optional) parameter is a function that can be invoked and passed in any nested actions in order to recursively run them through the normalization process. If your action does not allow for any nested actions to be included, then this parameter can be omitted.

The `normalize()` function should then inspect passed in action element to determine if it is "of interest". Typically, the code should look for the existence of a well-known top-level property on the action, but this is not strictly true. If the action is not one that your plugin should process, the function should just return void. 

If the action is of interest to your plugin, either for validation or modification, then perform the required processing, throwing an error if there is a problem. If the action element needs to be modified/rewritten, return the re-written value as the result of your function. 

Actions may fill in missing default values, or update "short-cut" syntax underneath the top-level property. In some cases, plugins may rewrite the top-level property (for example, in the case of an aliased name), or rewrite the entire action (in the case of normalizing primitive values into a formal action elements). 

NOTE: If you are modifying the action element, be careful to retain any other top-level properties that your plugin does not specifically understand, such as `on_success`, `on_failure`, or `debugger`. This is helpful for future compatibility.

# safe = true|false
Exporting the `safe` value is optional, but if not specified, hyperpotamus assumes that the plugin is **not** safe.

If a plugin indicates that it is "safe", then it means that the plugin should be trusted as something that will not harm the host system. (I.e. does not require file-system access, process execution or other actions that could be abused by script writers). There is no enforcement for plugins that are declared `safe=true` to restrict what they are able to do, however, the primary purpose is to allow hyperpotamus to be run in "safe mode" to allow for the processing of untrusted scripts. If you understand and trust a script, then unsafe mode can be used to provide more powerful processing plugins, such as shell-process execution, file-system access, etc.

# manual_interpolation = true|false
If `manual_interpolation` is **not** explicitly set to `true`, then macro values for the action element will be pre-processed by hyperpotamus before invoking the `process()` function. This is the default behavior and means that the `process()` method can handle any property values without being concerned about macros or intepolation.

# name
If `name` is not exported, then the filename (minus the '.js' extension) will be used as the name of the plugin.

In some cases, it is necessary to manually handle this interpolation during `process()`. To do this, export `manual_interpolation=true`. The plugin can call `context.interpolate(value)` to have the hyperpotamus engine replace any macros in the value. `manual_interpolation=true` is particularly important when expecting to allow deferred evaluation for nested actions, but there may be other reasons to find it useful.

# Writing your own action plugins
Because top-level property names of an action are used to identify which action does the processing, all of the data needed to configure an action should be nested underneath the named action's top-level property to avoid accidentally matching with other (or future) plugins. The hyperpotamus engine matches all top-level properties against all available plugins by name looking for matches. If more than one plugin matches, an error is thrown. 