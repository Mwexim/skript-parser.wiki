# Logging system explained

This particular article will provide some more information about the logging system we use in this project. It is not something 'unique' or 'magical': there are other projects out there that will use a similar if not the same approach to logging.

Nevertheless, explaining the ins and outs is always beneficial.

This document was made by Mwexim and is shared on the wiki to provide further information to potential contributors.

## Recursivity
The skript-parser logger is focused and based around recursivity, but what does it mean? The parser will start a process at a certain point. Most of these processes start with matching a string against a certain pattern. The logger will therefore recurse into a certain *logging state* or *logging context*. This means that the logger will say what it will be **doing next** and will add it to the list of things he was **doing already**.

Essentially, the logger has an internal `LinkedList` that holds the order of operations it was performing. When the logger starts matching a pattern (always the beginning of such order), it will add the `ErrorContext.MATCHING` to that internal list, basically saying "Hey, I'm matching some sh\*t right now".

When a new process is started, it will simply **replace** the latest process on the list.
A list of all processes, ordered by increasing priority:
* `NO_MATCH`: No match was found (yes, this is a context too!)
* `MATCHING`: When matching a string against a pattern
* `INITIALIZATION`: Syntax successfully matched and is now initialized
* `CONSTRAINT_CHECKING`: Syntax successfully initialized and is now checked for additional factors (such as types)
* `RESTRICTED_SYNTAXES`: All syntax checks have successfully passed and the syntax is now checked against the restrictions of the section it is currently in.

The moment an error occurs, the latest context is consulted and will be the final cause of the error. This means that errors can be precisely located in your code, which makes it very handy!

