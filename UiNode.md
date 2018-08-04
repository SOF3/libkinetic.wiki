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

### Conditional onStart handler (CoSH)
There may be up to one CoSH element directly under each UiNode. Multiple CoSHs may be joined and added to the same UiNode by `<or>` or `<and>`.

Each CoSH may have an `invert` attribute that inverts their output. The topmost CoSH (the one directly under a UiNode) may have an attribute `onFalse`, which determines the behaviour of this onStart handler:
- `skip` (**default**) skips the _execution_ part of the UiNode, and _still_ executes the _onComplete_ handlers
- `complete` skips the _exeuction_ part _and_ the _onComplete_ handlers, and approaches to the next node.
- `exit` terminates the whole libkinetic flow.
- `break` terminates the innermost subflow. Add the `breakTarget` attribute to specify the parent node ID of the subflow to terminate.

Types of CoSHs (in addition to `<or>` and `<and>`) include:

#### `<hasVar>`

#### `<predicate>`

#### `<permission>`