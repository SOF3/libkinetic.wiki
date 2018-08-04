Variables can persist data among nodes in the same flow.

Some nodes provide data outputs, but to use them in other nodes, the node must contain a `<return>` element with these attributes:
- `name`, required string: the data output name (defined by the node)
- `as`, optional string: your variable name (`A-Za-z0-9`); same as `name` if not specified
- `type`, optional string: the expected type of the variable. Will be validated in runtime if specified.

## Variable type
Variables can have these scalar types:
- `bool`
- `int`
- `float`
- `string`

In addition, collections of variables can be held in a set (unordered distinct collection of a specific type), a list (ordered collection of a specific type). They have prefixes `set:` and `list:`, e.g. a set of strings is `set:string`.

Multiple values of different types can be held in a single variable with a string map (`object`). A value in an object can be referenced by a `.`, e.g. `var.str` references the `str` value of the object variable named `var`.

## Scope
The scope of a variable determines how long the variable persists. The scope is always the innermost subflow in which the variable is declared in. A variable is declared by explicitly adding a `<var>` element or by a `<return>` in a node. Since a variable cannot be redeclared in the same scope or an inner scope, a `<return>` would overwrite a variable if it is already declared in the scope, and a `<var>` would result in a stratup error if it is already declared.