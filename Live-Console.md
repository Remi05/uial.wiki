The live console supports live querying of the UI using conditions along with context definitions (though limited to single lines) and imports. It can also perform interactions with the UI.

## Commands
- `cls `/ `clear `: Clears the console window.
- `exit `: Terminates the live console.
- `reset `: Resets the execution context, removing any definitions or imports.
- `root `/ `.` : Shows the current (root) context element.
- `ancestors `: Shows all the ancestors of the specified context/element.
- `children `/ `ls `/ `dir` : Shows all the direct children of the specified context/element.
- `descendants `: Shows all the descendants of the specified context/element (CAUTION: This command is likely to block execution for a long time for high-level elements such as the Desktop).
- `element`: Shows the specified context/element.
- `parent`: Shows the parents of the specified context/element.
- `subtree` : Shows the specified context/element and all its descendants.
- `all `: Shows all the contexts/elements matching the specified condition.
- `frompoint` : Shows the element at the specified location.
- `set-context` / `cd` : Sets the current context to the specified context/element (used for navigating the UI tree and/or defining sub-contexts).
- `run` : Runs the specified scenario (only provide the scenario name, without parentheses).
- `known` : Lists the named contexts under the specified context, if no context is specified the current context is used.
- `actions` : Lists the base interactions which are available in the specified context, if no context is specified the current context is used.
- `scenarios` : Lists the known scenarios in the execution context.
- `import-catalog` : Imports the specified script from github.com/Remi05/uial_catalog (the script needs to be specified as the file path relative to the repo root, e.g. `import-catalog windows11/taskbar.uial`).

## Navigating the UI tree
You can use the `set-context` or `cd` command to navigate the UI tree by specifying the context you want to set as the current context (either via a known context name or a condition). The current context is specified left of the carat. Running `set-context ..` or `cd ..` returns to the previously set context.
