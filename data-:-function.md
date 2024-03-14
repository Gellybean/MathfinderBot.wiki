Syntax:
- Definition: `-> (parameter1, parameter2, ...) { statement }`
- Call: `FUNCTION_NAME(parameter1, parameter2, ...)`

# Notes

Functions differ from expression chains (`1d20;1d20;1d20`) in a couple key ways:


- **Parameters** — Functions can have a number of parameters associated with it's execution. This is useful for creating re-usable scripts that can take various inputs.
- **Local Variables** — While you can still modify existing variables, any newly declared assignments are considered local, which means they only exist until the function has executed. This can be useful for expressions that require temporary variable assignment.
- **Recursion** — Functions can call themselves. This lets you create looping mechanisms.

 