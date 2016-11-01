# Scripts
A hyperpotamus script contains one or more steps. By default, steps are processed in order from the top to bottom, however, [actions](../actions) or other cli options can cause the processor to skip ahead, loop back to a previous step, repeat the current step, or jump to the end of the script.

Each step in a hyperpotamus script allows you to specify the following properties:
* **name**: The optional name of the step, can be used to jump to this step from an action *Pro-tip*: the name can also be used to document the purpose (like a comment) of your step and allow you to more easily identify the step in error messages.
* **actions**: one or more actions that will be processed.

## normalization
Hyperpotamus runs all input scripts through a process called [normalization](normalization). Normalization expands shortcuts, renames elements according to any aliases, adds default values for optional properties, and converts singular elements into an array as appropriate. 

A properly normalized script includes one top-level object that has a `.steps` property. It is very common for hyperpotamus scripts to be written using a shortcut that omits this top-level wrapper. The normalization process takes care of re-arranging this when possible. 

both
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
The main purpose of a step is to group a set of actions together so that they can be named, repeated, or skipped as a group.

# Steps
## name
The optional `name` property can be used to target a step for jump operations. Jump operations include `on_success` and `on_failure` properties of action elements, `iterate` actions and custom plugins. Although comments can easily be embedded in YAML scripts (but not JSON), giving your steps a name may make it easier for readers to understand the purpose of the step in your script. Certain error reporting may also reference the name of the step in the error message, making it easier to diagnose the cause of the failure.

NOTE: While step names are not technically required to be unique, if you intend to use the step-name as the target of a jump operation, only the first step matching the name will be used. Having multiple steps with the same name should be avoided.

## actions
Actions represent operations that hyperpotamus will perform. Actions typically serve one or more of the following purposes:
* Sending an HTTP request
* Validating/Capturing data from an HTTP response
* Script Control
* Modifying session variables
* Printing output/saving files

If an action succeeds, processing continues with the following action, unless the action specifically indicates a jump operation. If the action fails then an error is raised and reported, unless an on_failure value is specified. 

Each action supports two standard properties: `on_success` and `on_failure`. These properties specify either the name of the next step to be executed in the event of success/failure for the action, or another set of actions to be executed. If `on_success` or `on_failure` properties exist, they will override the default continue/abort flow of the script. 

```YAML
- actions:
   - equals: [ true, false ]
     on_failure: report

- actions: 
   print: This step will be skipped

- name: report
  actions:
   - print: true does not equal false
```

There are a few special keywords that can be used when jumping. 
* END - stops processing any further actions.
* NEXT - skips any remaining actions in the current step and jumps to the next step.
* SELF - repeats the current step, starting back over at the first action.

See the wiki-page about for more information about the specific [actions](actions) that are included with hyperpotamus.