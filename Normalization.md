# What is normaliztion?
Hyperpotamus runs all scripts through a process called normalization. The normalization process expands any shortcuts in the script and wraps singular elements into arrays where appropriate. The goal of normalization is to conform scripts that are entered with shortcut syntax into a common format. 

### The `normalized` marker property
When a script is passed into the `hyperpotamus.process()` method, it is first sent through the normalization process. During this process, the structure of the script may be altered to fit the standard structure. Once the script has been normalized, a boolean property `normalized: true` is added to the top-level element to indicate that the script has already been normalized and that it does not need to be re-analyzed in the future. If you plan to execute a script many times, for example in a loop, you can get a slight performance benefit by explicitly calling `var normalized_script = hyperpotamus.normalize(script)` to pre-normalize the script and then passing that into the `.process()` method.

NOTE: To see what the normalized version of your script looks like, run the hyperpotamus [command-line](command line interface) tool against your script with the `--normalize` flag. This will print out both the normalized YAML and JSON representations of your script. NOTE: Some data-types, such as functions, cannot be serialized to JSON.

## Normalization Example
```yaml
request: http://nodejs.org
response:
  - 200
  - /for easily building fast, scalable network applications/i
```

This script requests the homepage for http://nodejs.org and validates that the HTTP response code is 200 and that the given text appears on the page (case insensitive). After normalization, the script looks like:
```yaml
normalized: true
steps:
  - request:
      url: "http://nodejs.org"
      headers: {}
    response:
      actions:
        - status: 200
        - regex:
            pattern: "for easily building fast, scalable network applications"
            options: i
```

Or the JSON equivalent:
```json
{
  "normalized": true,
  "steps": [
    {
      "request": {
        "url": "http://nodejs.org",
        "headers": {}
      },
      "response": {
        "actions": [
          {
            "status": 200
          },
          {
            "regex": {
              "pattern": "for easily building fast, scalable network applications",
              "options": "i"
            }
          }
        ]
      }
    }
  ]
}
```