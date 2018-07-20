Variables can carry data from one node to another.

Some nodes provide data outputs, but to use them in other nodes, the node must contain a `<return>` element with these attributes:
- `name`, required string: the data output name (defined by the node)
- `as`, optional string: your variable name (`A-Za-z0-9`); same as `name` if not specified
- `type`, optional string: the expected type of the variable. Will be validated in runtime if specified.

## Variable type


## Scope
The scope of a variable determines how long the variable persists. The scope is always the innermost subflow in which the variable is declared in. A variable is declared by explicitly adding a `<var>` element or by a `<return>` in a node. Since a variable cannot be redeclared in the same scope or an inner scope, a `<return>` would overwrite a variable if it is already declared in the scope, and a `<var>` would result in a stratup error if it is already declared.