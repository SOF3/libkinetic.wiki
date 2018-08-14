## `<exit>`
Exits in the EXECUTE stage. Under normal circumstances, `<onComplete>` will not be executed, since the flow exits before reaching the COMPLETE stage.

## `<buffer>` (alias `<noOp>`)
Does nothing at all. Useful for fitting `<onStart>` statements in.

## `<call>`
Calls the wizard identified in the `id` attribute. (May be implemented later due to more complex wizard flow mechanism)

## `<series>`
Accepts UiNode child elements. In the EXECUTE stage, a `GroupFlowContext` is created and executes them one by one, unless a node returns a OUTCOME_SKIP with a non-null target.

## `<mux>` (alias `<index>`)
Accepts `<option>` elements, each of which contains exactly one UiNode. The `<option>` may contain attributes `commandName` and `displayName`. The `commandName` is the mnemonic name of the option used for typing in command. The `displayName` is the formatted and translated option displayed to the user.

Depending on the [[flow variable|Variable]] named in the `var`, one of the options will be executed. If the variable is not set (null), a `<list>` is displayed to let the user define `var`. Each child can have an `indexName` UserString attribute to set the text displayed in the list form.

The option is executed in the same scope. If multiple nodes should be executed in the same option, wrap them with a `<series>`, which starts an inner flow scope.

## `<index>`
This node is equivalent to a `<list>` and a `<mux>`. A `<list>` is first displayed with the options inside the mux, then the selected option is executed like an option in a mux as selected by the user in the options.

Accepts a `var` attribute, which would skip the `<list>` and behave like `<mux>` if set (not null). Each child UiNode needs to have an `indexName` UserString attribute, which is used in the `<list>` part.

## `<form>`
- For players: Displays a [[CustomForm]] (FormAPI/customui/PocketMine name: `CustomForm`, MCPE network name: `custom_form`) with hardcoded elements.
- For non-players: Each element is displayed as a separate `/cont` step. Just typing `/cont` will use the default value.

For each element with an `id` attribute, a return with the name as the `id` and the value as the element value.

## `<list>`
- For players: Displays a list form (FormAPI/customui name: `SimpleForm`, PocketMine name: `MenuForm`, MCPE network name: `form`).
- For non-players: Displays a list of options, can be chosen through `/cont <option ID>`.

The list form has three parts: a `<before>` header, a dynamic list and an `<after>` footer.

The header and footer behave like an `<index>`. The inner nodes, just like those in `<index>`, would be executed in the same scope. The next node to execute after the inner node would be the next node in the `<series>` after the `<list>`. To re-execute the `<list>` from the inner node, it should provide a UiNodeOutcome of OUTCOME_SKIP targeting the `<list>` node.

The contents of the dynamic list are provided by the controller in the `provider` attribute(`IconListProvider`/`ListProvider`). The value is returned as `option`.

If the `autoSelect` attribute is `true`, and there is only one option, it is automatically clicked.

If the `autoSelect` attribute is `true`, and the provider provides no options, it is automatically cancelled.

## `<info>`
Displays a modal form (FormAPI name: `ModalForm`, customui name: `ModalWindow`, PocketMine name: `ModalForm`, MCPE network name: `modal`).

## `<recurForm>`
A recurring [[CustomForm]]. The elements are hardcoded and displayed repeatedly, and each recurrence maps to one value provided by the controller `provider` (`ListProvider`).

## `<dynForm>`
This is a complex structure list creator. Its UI for players has two windows:

- Item list: a `<list>` displaying the options
  - `<before>`
    - An "Add" `<form>`: displays the [[CustomForm]] to create a list entry, elements hardcoded in the `<dynForm>`
    - A "Delete" `<list>`:
      - `<before>`
        - A "Cancel" button that goes back to the main item list `<list>` without affecting the actual list
      - The dynamic list is the "draft" list, and clicking on each will delete it and return to this delete `<list>`
      - `<after>`
        - A "Finish" button that applies the "draft" list to the actual list, and returns to the main item list `<list>`
  - The dynamic list is the items that have been added
  - `<after>`
    - A "Confirm" button that will finish executing the node
