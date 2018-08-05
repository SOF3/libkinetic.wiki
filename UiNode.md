A UiNode is a step in the [[libkinetic flow|Flow]]. The lifecycle of a UiNode is like this:
- Start: The node's onStart handlers are called.
  - They may bring the node to the completion state directly.
  - They may bring the node to the post-completion state directly, determining the next node to execute.
  - They may create variables at the node scope.
- Execution: The node executes normally.
- Completion: The node's onComplete handlers are called.
  - They may determine the next node to execute. The next node can be another node in the current subflow, or a

There are many types of UiNode.
- Flow control nodes
  - `<exit>`: the flow should be terminated after this node
  - `<buffer>`: the execution part does nothing at all. Useful for inserting some `onStart`/`onComplete` handlers here.
  - `<call>`: calls a wizard.
- UiNode groups: contains other UiNodes inside
  - `<switch>`: Selects one child based on a controller
  - `<series>`: Execute children one by one
  - `<index>`: Equivalent to a `<list>` with a `<switch>`
- Standard user interface:
  - `<form>`: literal CustomForm
  - `<list>`: dynamic MenuForm
  - `<info>`: ModalForm, can be combined with `<switch>` to handle yes/no buttons
- Advanced user interface:
  - `<recurForm>`: a CustomForm with recurring elements. Literal elements per iteration. Number of iterations determined by a provider.
  - `<dynForm>`: a complex wizard with a MenuForm whose elements can be added or edited with another CustomForm or deleted.

## onStart handler
The onStart handlers of a UiNode are elements in the `<onStart>` element of a UiNode. Each handler can be any of the following.

### `<controller>`
Executes an `OnStartHandler` controller class.

### Conditional handler
Conditional handlers are descirbed in the [conditional handlers](#conditional-handlers) section. The topmost conditional handlers may have the following onTrue/onFalse actions:
- `next` (**default for `onTrue`**) does nothing and approaches to the next _onStart_ handler.
- `skip` (**default for `onFalse`**) skips the _execution_ part of the UiNode, and _still_ executes the _onComplete_ handlers
- `complete` skips the _exeuction_ part _and_ the _onComplete_ handlers, and approaches to the next node.
- `restart` rewinds to the first _onStart_ handler and executes themagain.
- `exit` terminates the whole libkinetic flow.
- `break` terminates the innermost subflow. Add the `onTrueTarget`/`onFalseTarget` attribute to specify the parent node ID of the subflow to terminate, just like labelled loops in Java.

There may be multiple trees of conditional handlers under the same `<onStart>`, and they will be executed top-down.

## onComplete handler
The onComplete handlers of a UiNode are elements in the `<onComplete>` element of a UiNode. Each handler can be any of the following.

### `<controller>`
Executes an `OnCompleteHandler` controller class.

### `<always>`
`<always action="xxx"/>` is the alias of `<const value="true" ifTrue="xxx"/>` (`<const>` is a conditional handler).

### `<goto>`
Determines the next node to execute, specified by node ID in the `target` attribute. The next node must be a sibling of the current UiNode or any of its executing parents.

### Conditional handler
Conditional handlers are described in the [conditional handlers](#conditional-handlers) section. The topmost conditional handlers may have the following onTrue/onFalse actions:
- `next` (**default for `onFalse`**) does nothing and approaches to the next _onComplete_ handler.
- `start` (**default for `onTrue`**) executes the node again from the _onStart_ handlers.
- `execute` executes the node again without executing the _onStart_ handlers.
- `recomplete` rewinds to the first _onComplete_ handler and executes them again.
- `exit` terminates the whole libkinetic flow.
- `break` terminates the innermost subflow. Add the `onTrueTarget`/`onFalseTarget` attribute to specify the parent node ID of the subflow to terminate, just like labelled loops in Java.

There may be multiple trees of conditional handlers under the same `<onStart>`, and they will be executed top-down.

## Conditional handlers
Conditional handlers are nodes that can emit either true or false. They may have `onTrue`/`onFalse` attributes determining the behaviour of the currently executing node.

Multiple conditional handlers may be joined and added to the same UiNode by `<or>`, `<xor>` or `<and>`. In addition, each conditional handler may have a `not` attribute that inverts its own output (but not the output of its children; this is different for `<or>` and `<and>` according to de Morgan's theorem).

Conditions are evaluated top-down and follow short-circuit rules. That is, if a condition under an `<or>` returns a true value, or if a CoSH under an `<and>` returns a false value, the next conditions will not be evaluated. Short-circuiting may be disabled by setting the `shortCircuit="false"` attribute on the `<or>`/`<and>`. There is no short-circuit for `<xor>`.

Types of conditions (in addition to the group permissions `<or>`, `<xor>` and `<and>`) include:

#### `<hasVar>`
Checks if a [[flow variable|Variable]] exists and is not null.

An attribute `name` specifies the name of the variable to check.

#### `<predicate>`
Triggers a `UserPredicate` controller specified in the `controller` attribute.

#### `<permission>`
Checks if the user has the permission in the `name` attribute.

#### `<const>`
Returns the constant boolean value in the `value` attribute.