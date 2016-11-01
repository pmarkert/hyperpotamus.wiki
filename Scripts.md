# Script Structure
A hyperpotamus script contains one or more steps. By default, steps are processed in order from the top to bottom, however, [actions](../actions) or other cli options can cause the processor to skip ahead, loop back to a previous step, repeat the current step, or jump to the end of the script.

Each step in a hyperpotamus script allows you to specify the following properties:
* **`.name`**: The optional name of the step, can be used to jump to this step from an action *Pro-tip*: the name can also be used to document the purpose (like a comment) of your step and allow you to more easily identify the step in error messages.
* **`.actions`**: one or more actions (if the value is an array) that will be processed.

# Normalization
Hyperpotamus runs all input scripts through a process called [normalization](normalization). Normalization expands shortcuts, renames elements according to any aliases, adds default values for optional properties, and converts singular elements into an array as appropriate. Any top-level objects that do not have a `.name` property will be converted into actions.

A properly normalized script includes one top-level script wrapper object with a `.steps` property. The steps is an array of step objects. It is very common for hyperpotamus scripts to be written using a shortcut syntax that omits this top-level wrapper. The normalization process takes care of re-arranging things when possible. 

So through the normalization process, both
```YAML
- actions:
   - {action1}
   - {action2}
```
and
```YAML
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

To see the normalized form of any script, simply add the --normalize option to the cli. Because YAML can be confusing from an indentation perspective, you may get confused about what is a property of an object vs. a sub-property of a nested object. Using the --normalize option can give you an indication of how hyperpotamus understood your script and can help point out issues with your script formatting.

(**Pro-tip**): The normalization process adds a top-level `normalized: true` property to the script wrapper. This property indicates to hyperpotamus that the normalization process has already been completed on the script. This prevents hyperpotamus from spending further processing overhead trying to analyze and conform the script to the normalized structure. This is used by hyperpotamus internally when the script is going to be executed multiple times (such as in a loop or across a .csv file). You can manually add the `normalized: true` property into your script, which will cause hyperpotamus to bypass the normalization process, but do not do this if you are not absolutely sure of what you are doing. The small performance gain is not worth the time you may spend debugging strange behavior if you made a mistake in the manual normalization of the script. :)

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