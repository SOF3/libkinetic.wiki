A "flow" refers to a chain of user interface based on consecutive user interaction. How long is a "chain"? It can be a simple command execution with no other user interface components, or it can be a series of UI forms, or it can be a series of commands, UI forms, block clicking, moving, etc.

In code, a flow is represented by a `FlowContext` object. It provides the following properties and methods:
- the user of the flow (can be any CommandSender)
- the flow history (which [[UiNode]]s the user has executed) and the ability to go backward (if allowed by the [[UiNode]])
- a scope of variables
- the parent flow, if any.

## Entering a flow

## Exiting a flow

## Flow variables

## Subflows

## Flow history