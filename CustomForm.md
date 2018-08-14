CustomForm (FormAPI/customui/PocketMine name: `CustomForm`, MCPE network name: `custom_form`) is a client builtin form type that shows an arbitrary number of elements in the order given by the server. Elements can be read-only or editable (requires a value input).

For non-players, elements are sent as messages one by one, until an editable element requires a value, then the user is required to run the cont command.

## Elements
### `<label>`
For players: Similar to a `<p>` in HTML, displaying the text in the `text` UserString attribute.

For non-players: Sends a line containing data in the `text` attribute.

### `<input>`
For players: Similar to `<label> <input type="text">` in HTML. The `text` UserString attribute is displayed in the label. The `placeholder` UserString attribute is displayed as gray text in the input if there is no input. The `default` attribute is set as the default string as-is.

For non-players: Sends two lines:
```
Please answer: TEXT
Type this command: CONT_NAME <PLACEHOLDER>`
Default: DEFAULT
```

`CONT_NAME` is the detected preferred name for the cont command. `TEXT` is the `text` UserString attribute. `PLACEHOLDER` is the `placeholder` UserString attribute, or "answer" if not set. The last line is only displayed if the `default` attribute is set, and the `default` value will be used if the user runs the cont command without arguments.


