# Sessions
When a hyperpotamus script is processed, a "session" object is tracked for the duration of the script execution. The session object is essentially a set of name/value pairs. These name-value pairs can be used by the [interpolation](interpolation) engine to modify request parameters, response actions, or show up in the reported script output.

A hyperpotamus session can start out empty, or may be pre-populated with data about the specific transaction to be executed. Examples might include a username and password for an account to be used. Currently session values are simple keys and the values may be strings (or values that can be coerced to strings) or arrays of strings/coercible.

When starting a hyperpotamus script, the session can optionally be passed in. If the session is omitted, a blank-session is created by default. In the "done" [callback](callback), the final session state is returned as one of the parameters.

As response actions are processed, newly captured values are stored into the session for use by later activity.