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

## onStart/onComplete handler
The onStart/onComplete handlers of a UiNode are elements in the `<onStart>`/`<onComplete>` element of a UiNode.

onStart/onComplete handlers can modify the node state and restart/skip it. The following behaviour are available:
- `start`: starts from the first _onStart_ handler again.
- `nil`: nothing special, approaches to the next _onStart_/_onComplete_ handler.
- `execute`:
  - For _onStart_: skips any remaining _onStart_ handlers and starts execution directly.
  - For _onComplete_: restarts execution.
- `complete`:
  - For _onStart_: skips the remaining _onStart_ handlers and execution, jumps to the first _onComplete_ handler.
  - For _onComplete_: restarts from the first _onComplete_ handler.
- `skip`: Skips the whole node (skips execution, skips all remaining _onStart_/_onComplete_ handlers), approaches to the next node in the flow. The next node can also be specified using `target`/`ifTrueTarget`/`ifFalseTarget`, which must be a sibling of the current UiNode or an of its executing parents.
- `break`: Breaks a subflow, skipping any execution and remaining _onStart_/_onComplete_ handlers. The `ifTrueTarget`/`ifFalseTarget` can be used to specify the subflow level to break. By default, it breaks the current UiNode's parent flow.

Each handler can be any of the following:

### `<controller>`
Executes an `OnStartHandler` controller class.

### Conditional handler
Conditional handlers are descirbed in the [conditional handlers](#conditional-handlers) section. The topmost conditional handlers may have the `onTrue` and /`onFalse` attributes specifying the node state behaviour.

There may be multiple trees of conditional handlers under the same `<onStart>`, and they will be executed top-down.

## onComplete handler
The onComplete handlers of a UiNode are elements in the `<onComplete>` element of a UiNode. Each handler can be any of the following.

### `<controller>`
Executes an `OnCompleteHandler` controller class.

### `<always>`
`<always action="xxx"/>` is equivalent to `<const value="true" ifTrue="xxx"/>` (`<const>` is a conditional handler).

### `<goto>`
`<goto target="xx.yy"/>` is equivalent to `<const value="true" ifTrue="goto" ifTrueTarget="xx.yy"/>` (`<const>` is a conditional handler).

### Conditional handler
Conditional handlers are described in the [conditional handlers](#conditional-handlers) section. The topmost conditional handlers may have the following onTrue/onFalse actions:
- `next` (**default for `onFalse`**) does nothing and approaches to the next _onComplete_ handler.
- `restart` (**default for `onTrue`**) executes the node again from the _onStart_ handlers.
- `execute` executes the node again without executing the _onStart_ handlers.
- `recomplete` rewinds to the first _onComplete_ handler and executes them again.
- `exit` terminates the whole libkinetic flow, skipping the other _onComplete_ handlers.
- `goto` skips the other _onComplete_ handlers and goes to the next UiNode in the flow. The next node can also be specified using the `onTrueTarget`/`onFalseTarget` attribute. The target node must be a sibling of the current UiNode or any of its executing parents, terminating inner subflows (without triggering their `onComplete`) if necessary.
- `break` terminates the innermost subflow. Add the `onTrueTarget`/`onFalseTarget` attribute to specify the parent node ID of the subflow to terminate, just like labelled loops in Java. Skips the other _onComplete_ handlers.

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