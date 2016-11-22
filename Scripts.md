# Script Structure

## Top-level script element

```YAML
 steps:
   - name: step_name
     actions:
       - {action1}
       # ...
       - {actionN}
   # ...
   - name: Step_N
     actions:
       - {action1}
       #...
       - {actionN}
 normalized: true
```

A hyperpotamus script instructs the processor how to do your bidding and is typically loaded from a YAML or JSON text-file. The top-level object in a script has the following properties: 

### `.steps` property
The `steps` property is an array of one or more steps to be processed by hyperpotamus. Steps are processed from the top to bottom in the order they appear in the array, however, [actions](actions) can cause the processor to skip ahead to another step, loop back to a previous step, repeat the current step, or jump to the end of the script. There are also command-line options that can be used to tell hyperpotamus to start processing a script at a specific step.

***Shortcut:*** The top-level script object can be omitted entirely in which case, [normalization](normalization) will auto-wrap the entire document as the value of the `.steps` property of an inferred script element. The presence/absence of a `.steps` property is the determining factor.

***Shortcut:*** If the value of the `.steps` property is not an array, [normalization](normalization) will convert the value into an array containing a single step. This shortcut can be combined with the one above such that a script can be written as a single step object at the top-level.

### `.normalized` property
The optional `normalized` property is a boolean value on the script-element that is used to indicate whether or not a script has been pre-normalized or not. Typically this property should be omitted and hyperpotamus will normalize the script before processing (see [normalization](normalization)). Internally, when hyperpotamus normalizes a script, it adds `normalized: true` as a marker property to the top-level script element to prevent further analysis/processing over-head. If a script is executed multiple times (for example in a loop or across a .csv file), this improves the execution performance. 

While you can explicitly set this value on scripts before running them, it is discouraged for a few reasons: 

1. Some of the validation checks against the structure of your script will be bypassed. 
2. Hyperpotamus and extension plugins do not guarantee backwards compatibility for their post-normalized outputs. (i.e. as long as the input script elements accepted by a plugin remain backward compatible, plugins are free to modify how they write the post-normalized output without breaking compatibility.)
3. The small performance gain that you may get by pre-normalizing scripts is rarely worth the extra effort you will spend debugging mis-matched elements or properties.

Nevertheless, you can see the normalized form of any script by using the `--normalize` option when running the command-line interface. YAML can be a bit confusing from an indentation and syntax perspective at first, so it can be helpful to see the normalized form of a script. This may give you some indications about how hyperpotamus understood or interpreted your input. Using the `--normalize` option shows both the YAML and JSON versions of the script. 

It is important to note that JSON, which is a sub-set of YAML, is not able to represent some of the richer structures and data-types that YAML is able to convey (such as RegExp, functions, linked-references, and include files). When displaying a normalized script that contains values that cannot be serialized to JSON, the formatter will do it's best, but values may simply be missing from the displayed output. This means that JSON output is not guaranteed to be "round-trippable", if non-representable elements are present.

## Step elements
Steps represent a block of actions to be processed. Steps have the following properties:

### `.name` property
*[optional]* The name of the step. Step names serve a few purposes:

1. The name can be used to identify the step as the target of a jump operation. Jump operations include `goto` actions, `on_success` and `on_failure` properties for any action element, and the `next` property of an `iterate` action. Custom extensions and javascript functions can also trigger jump operations.
2. The name can be used as the target for the command-line `--init` or `--start` options.
3. The name is useful for documenting the purpose/meaning of the step. 
4. The name of a step is also output in any error messages so it can be easier to identify which step is failing when steps are named.

NOTE: While step names are currently not required to be unique, if you intend to use the step-name as the target of a jump operation, only the first step matching the name will be used. In the future, uniqueness for step names may be enforced. For now, having multiple steps with the same name should be avoided.

### `.actions` property
An array of one or more action elements to be processed.

***Shortcut:*** The step element can be omitted entirely in which case, [normalization](normalization) will auto-wrap the content as the value of the `.actions` property of an inferred step element. The presence/absence of an `.actions` property is the determining factor.

***Shortcut:*** If the value of the `.actions` property is not an array, [normalization](normalization) will convert the value into an array containing a single action. This shortcut can be combined with the one above such that a step can be written as a single action object (or an array of action objects). Combining this with the shortcuts for the top-level script object, an entire hyperpotamus script can be written as a top-level action (or array of actions).

```YAML
# Minimalist script example
{action1}
```
will be normalized to
```YAML
- steps:
   - actions:
      - {action1}
normalized: true
```

## Action elements
Actions represent the individual operations that hyperpotamus should perform. Actions typically serve one or more of the following purposes:

* Sending an HTTP request
* Validating/Capturing data from an HTTP response
* Script flow control
* Modifying session variables
* Prompting the user for input values
* Printing output/saving files

All actions, including the built-in hyperpotamus actions, are implemented via processing plugins.

The properties supported/required for each individual action are highly dependent upon the specific action and the plugin that processes the action, however, each action supports a few standard properties. The property names on an action element (excluding the standard properties mentioned below) are used to determine which plugin will process an action. See the documentation for [actions](actions).

### `.on_success`/`.on_failure`
*[optional]* These properties modify the control flow in a script in the event of the success or failure of an action. The value of the property can be a simple string value, an action, or an array of actions.

If the value of `on_success` or `on_failure` is a string, then it is assumed to specify the name of the next step to be executed. This will be normalized into a `goto` action by the processor. If the value is an action/array of actions, then those actions will be processed in the event of a corresponding success/failure of the containing action. If an action fails and an `on_failure` property is present, the normal error handling and reporting will be disabled and the specified actions will be executed instead. This is the primary mechanism for handling errors in hyperpotamus scripts.

```YAML
- actions:
   # This action will fail and jump to the 'report' step below
   - equals: [ true, false ]
     on_failure: report

- actions: 
   print: This step will be skipped

- name: report
  actions:
   - print: Confirmed: true does not equal false.
```

### `debugger`
The debugger property on an action can be set to `true` to trigger a breakpoint for debugging hyperpotamus scripts. This will cause the processor to break/pause before executing the action so that you can step into the plugin operations and inspect the logic. For information about debugging hyperpotamus scripts, see [debugging with hdb](debugging).

```YAML
- print: This will be debuggable
  debugger: true
```

See the wiki-page about for more information about the specific [actions](actions) that are included with hyperpotamus.

# Script Normalization
Hyperpotamus runs all input scripts through a process called [normalization](normalization). Normalization conforms scripts to the standard syntax, expanding shortcuts, renaming elements according to any aliases, adding default values for optional properties, and converting singular elements into an arrays as appropriate. 

Any top-level objects that do not have an  `.actions` property are assumed to be actions and will be added to an auto-generated step during the normalization process. It is very common for hyperpotamus scripts to be written using a shortcut syntax that specifies actions and/or steps as a top-level array. 

As an example, both
```YAML
- {action1}
- {action2}
```
and
```YAML
- actions:
   - {action1}
   - {action2}
```
will be normalized into the following:
```YAML
steps:
  - actions:
      - {action1}
      - {action2}
normalized: true
```

