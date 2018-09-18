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

## `<form>`
Displays a [[CustomForm]] with hardcoded elements.
- For players: Displays a [[CustomForm]].

For each element with an `id` attribute, a return with the name as the `id` and the value as the element value.

## `<list>`
- For players: Displays a list form (FormAPI/Steadfast2 name: `SimpleForm`, PocketMine name: `MenuForm`, MCPE network name: `form`).
- For non-players: Displays a list of options, can be chosen through `cont <option ID>`.

The list form has three parts: a `<before>` header, a dynamic list and an `<after>` footer.

The header and footer behave like an `<index>`. The inner nodes, just like those in `<index>`, would be executed in the same scope. The next node to execute after the inner node would be the next node in the `<series>` after the `<list>`. To re-execute the `<list>` from the inner node, it should provide a UiNodeOutcome of OUTCOME_SKIP targeting the `<list>` node.

The contents of the dynamic list are provided by the controller in the `provider` attribute(`IconListProvider`/`ListProvider`). The value is returned as `option`.

If the `autoSelect` attribute is `true`, and there is only one option, it is automatically clicked. If the `autoSelect` attribute is `true`, and the provider provides no options, it is automatically cancelled.

The default value can be set in the variable indicated by the `defaultVar` attribute. This value will not be validated. It cannot be used to trigger `<before>` or `<after>` nodes.

It is safe to set flow variables in the provider implementation and reference them in the `title` and `synopsis` attributes.

## `<info>`
- For players: Displays a modal form (FormAPI name: `ModalForm`, Steadfast2 name: `ModalWindow`, PocketMine name: `ModalForm`, MCPE network name: `modal`).
- For non-players: Display the texts and allows two choices `cont y` and `cont n`. Can be aliased.

The modal form has a `title` and a `synopsis`, both of which are UserString attributes. There can be two followup actions, as specified by the `<yes>` and `<no>` UiNodes, acting like a `<mux>`.

The `<yes>` and `<no>` nodes have a format similar to `<index>` `<option>`s: a `commandName` string attribute (default `y`/`n`), a `displayName` UserString attribute (default `libkinetic.modal.yes`/`libkinetic.modal.no`, by default resolving into `Yes`/`No`) and a UiNode inside.

While ModalForm cannot be cancelled in clients (for players), in non-player interface, the flow can still be cancelled if the user does not respond to the node within the timeout. Hence, the `timeout`, `onCancel` and `onCancelTimeout` attributes are still accepted in `<info>`.

## `<recurForm>`
A recurring [[CustomForm]]. The elements are hardcoded and displayed repeatedly, and each recurrence maps to one value provided by the controller `provider` (`ListProvider`).

## `<dynForm>`
This is a complex structure list creator. The 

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
