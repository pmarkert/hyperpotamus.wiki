# Script Structure
A hyperpotamus script contains one or more steps. Steps are blocks of actions to be processed. Steps are processed in order from the top to bottom as the appear in the script, however, [actions](../actions) or other cli options can cause the processor to start at a specific step, skip ahead to another step, loop back to a previous step, repeat the current step, or jump to the end of the script.

Steps have the following properties:
* **`.name`**: The optional name of the step. The name can be used to identify the step as the target of a jump action. The name is also useful for documenting the purpose of the step. The name of your step is also output in error messages and so can allow you to more easily which step is failing in error messages.
* **`.actions`**: one or more actions (if the value is an array) that will be processed.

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

A fully normalized script includes a single top-level object with a `.steps` array and a `.normalized` property having a value of `true`. 

To see the normalized form of any script, simply add the --normalize option to the cli. Because YAML can be confusing from an indentation perspective, it can get confusing what properties belong to which objects. Using the --normalize option to show both the YAML and JSON versions of the script can give you an indication of how hyperpotamus understood your script and can help point out issues with your script formatting.

(**Pro-tip**): As mentioned, the normalization process adds a top-level `normalized: true` property to the script wrapper. This property indicates to hyperpotamus that the normalization process has already been completed on the script. This prevents hyperpotamus from needing to spend further time processing and checking the script to analyze and conform the script to the normalized structure. The `normalized: true` flag is used by hyperpotamus to prevent re-normalization if the script is going to be executed multiple times (such as in a loop or across a .csv file). If you are 100% certain about the structure of your script (or if you have used --normalize to see the fully normalized version), you can add the `normalized: true` property into a script to save a small amount of processing time. The small performance gain is not worth the time you may spend debugging strange behavior if you made a mistake in the manual normalization of the script. :)

# Steps
The main purpose of a step is to represent a block or group of actions that can be named, repeated, referenced, skipped, or targeted as a group.

## `.name`
The optional `.name` property can be used to target a step for jump operations. Jump operations include `goto` actions, `on_success` and `on_failure` properties for action elements, `iterate` actions, the `--init` and `--start` cli options and other custom plugins. 

Although comments can easily be embedded in YAML scripts (but not in JSON), giving your steps a name may make it easier for readers to understand the purpose of the step in your script. Certain error reporting may also reference the name of the step in the error message, making it easier to diagnose the cause of the failure.

NOTE: While step names are not technically required to be unique, if you intend to use the step-name as the target of a jump operation, only the first step matching the name will be used. Having multiple steps with the same name should be avoided.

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