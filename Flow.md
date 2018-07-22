A flow is a concept to describe a continuous group of [[UiNode]]s for a specific purpose. To be precise, every UiNode or [[wizard]] containing other nodes, as well as every UiNode directly under the root element, will create a UiFlow when executed. Therefore, there can be subflows nested a big flow.

In code, a flow is represented by a `FlowContext` object. It provides the following properties and methods:
- the user of the flow (can be any CommandSender)
- the flow history (which [[UiNode]]s the user has executed) and the ability to go backward (if allowed by the UiNode)
- a scope of [[variables|Variable]]
- the parent flow, if any.

## Starting a flow
A flow can be started by executing code (by calling `KineticManager::startFlow($nodeId)`) or by an _entry hook_. There are two predefined types of entry hooks:

## Entering in a nested flow
Entering in a deeply nested node (in the middle of a nested UiParentNode) is a complicated issue. Let's look at this simplified example:

```xml
<kinetic>
  <series id="series1">
    <series id=".series2">
      <require id="wizard1">
        <return name="a"/>
      </require>
      <series id=".series3">
        <info id=".info"/> <!-- entry point here -->
      </series>
    </series>
  </series>
</kinetic>
```