# Script Structure

## top-level script element

```YAML
 steps:
   - name: step_name
     actions:
       - {action1}
       - {action2}
   - name: Step Two
     actions:
       - {action3}
       - {action4}
 normalized: true
```

A hyperpotamus script is a YAML (or JSON) text-file that instructs the processor how to do your bidding. The top-level object in a script has the following properties: 

### `.steps` property
The `steps` property is an array of one or more steps to be processed by hyperpotamus. Steps are processed from the top to bottom in the order they appear in the array, however, [actions](actions) can cause the processor to skip ahead to another step, loop back to a previous step, repeat the current step, or jump to the end of the script. There are also command-line options that can be used to tell hyperpotamus to start processing a script at a specific step.

**Shortcut:** During normalization, if the value of the `steps` property is not an array, it will be converted into an array containing the single step value.

### `.normalized` property
The optional `normalized` property is a boolean value on the script-element that is used to indicate whether or not a script has been pre-normalized or not. Typically this property should be omitted and hyperpotamus will normalize the script before processing (see [normalization](normalization)). Internally, when hyperpotamus normalizes a script, it adds `normalized=true` as a marker property to the top-level script element to prevent further analysis/processing over-head. If a script is executed multiple times (for example in a loop or across a .csv file), this improves the execution performance. 

While you can explicitly set this value on scripts before running them, it is discouraged for a few reasons: 

1. Some of the validation checks against the structure of your script will be bypassed. 
2. Hyperpotamus and extension plugins do not guarantee backwards compatibility for their normalization outputs. (i.e. as long as the input script elements accepted by a plugin remain backwards compatible, plugins are free to modify how they update the post-normalization output without breaking compatibility.)
3. The small performance gain that you may get by pre-normalizing your scripts is rarely worth the extra effort you may spend debugging mis-matched elements or properties.

Nevertheless, you can see the normalized form of any script by adding the `--normalize` option when running the command-line interface. Because YAML can be somewhat confusing from an indentation and syntax perspective at first, it can be helpful to see the normalized form of a script. Using the `--normalize` option shows both the YAML and JSON versions of the script and can give an indication of how hyperpotamus and any extension plugins understands/interprets a script. 

It is important to note that JSON, which is a sub-set of YAML, is not able to represent some of the richer structures and data-types that YAML is able to convey. When displaying the normalized script containing values that cannot be serialized to JSON, the formatter will do it's best, but values may simply be missing from the displayed output.

## step elements
Steps represent a block of actions to be processed. Steps have the following properties:

### `.name` property
*[optional]* The name of the step. Step names serve a few purposes:

1. The name can be used to identify the step as the target of a jump operation. Jump operations include `goto` actions, `on_success` and `on_failure` properties for any action element, and the `next` property of an `iterate` action. Custom extensions and javascript functions can also trigger jump operations.
2. The name is useful for documenting the purpose/meaning of the step. 
3. The name of a step is also output in any error messages so it can be easier to identify which step is failing when steps are named.

NOTE: While step names are currently not required to be unique, if you intend to use the step-name as the target of a jump operation, only the first step matching the name will be used. In the future, uniqueness for step names may be enforced. For now, having multiple steps with the same name should be avoided.

### `.actions` property
An array of one or more action elements to be processed. 

**Shortcut:** If the value of a step's `actions` property is not an array, it will be converted to an array containing the single action element value.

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

## `.actions`

Actions represent operations that hyperpotamus will perform. Actions typically serve one or more of the following purposes:
* Sending an HTTP request
* Validating/Capturing data from an HTTP response
* Script Control
* Modifying session variables
* Printing output/saving files

Each action supports two standard properties: `on_success` and `on_failure`. These properties either specify the name of the next step to be executed, or another set of actions to be executed. If the `on_success` or `on_failure` properties exist, they will override the default continue/abort flow of the script. If an action succeeds, does not explicitly indicate a jump operation and there is no `on_success` property, processing continues with the following action. If the action fails and there is no `on_failure` property, then an error is raised and reported. 

```YAML
- actions:
   # This action will fail and jump to the 'report' step below
   - equals: [ true, false ]
     on_failure: report

- actions: 
   print: This step will be skipped

- name: report
  actions:
   - print: Apparently, true does not equal false
```

NOTE: if the `on_success` or `on_failure` is a simple string value, it will be normalized into a goto action to the named step. `on_success: next_item` will be normalized to `on_success: { goto: next_item }`.

## Jump keywords
There are a few special keywords that can be used when executing a jump/goto command: 
* END - stops processing any further actions.
* NEXT - skips any remaining actions in the current step and jumps to the next step.
* SELF - repeats the current step, starting back over at the first action.

See the wiki-page about for more information about the specific [actions](actions) that are included with hyperpotamus.