A flow is a concept to describe a continuous group of [[UiNode]]s for a specific purpose. To be precise, every UiNode or [[wizard]] containing other nodes, as well as every UiNode directly under the root element, will create a UiFlow when executed. Therefore, there can be subflows nested a big flow.

In code, a flow is represented by a `FlowContext` object. It provides the following properties and methods:
- the user of the flow (can be any CommandSender)
- the flow history (which [[UiNode]]s the user has executed) and the ability to go backward (if allowed by the UiNode)
- a scope of [[variables|Variable]]
- the parent flow, if any.

## Starting a flow
A flow can be started by executing code (by calling `KineticManager::startFlow($nodeId)`) or by an _entry hook_. There are two predefined types of entry hooks:

### `<command>`
Example:

```xml
<series id="foo">
  <var name="quz" type="int"/>
  <command name="bar">
    <alias>qux</alias>
    <arg name="command.bar.arg.quz" as="quz"/>
  </command>
</series>
```

The command name and aliases are _configurable_, i.e. you can use the format `config:corge.grault`, which will be substituted with the nested element `corge`.`grault` in the plugin config file.

The command can have arguments, which will be stored into [[flow variables|Variable]]. Each argument has a `name`, which is a _user string_ (i.e. it will be translated by [[KineticAdapter]]'s `getTranslation()` method), and an `as` attribute, which is the variable name that the argument value will get stored into. If less arguments than required are provided by the user, the last variables will not be set. The developer should validate and request the required variables again behind the `<command>`. The argument type will be detected from the variable type. Note that `<command>` `<arg>`s cannot be used to declare variables.

Each argument can have an `adapter` controller attribute that implements the `StringInputAdapter` interface to validate and parse the argument differently. In addition, the command can have an `onCommand` controller attribute that implements the `AsyncRunnable` interface, which is executed after arguments are preprocessed and before the node starts.

### `<touch>`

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

## Standard flow controls
Standard flow controls like `if`, `while`, etc. could be implemented through onStart and onComplete handlers.

To implement an `if`, use a conditional onStart handler with `onTrue="next" onFalse="complete"`. If multiple nodes are involved, wrap them with a `<series>` just like multiple statements in an `if` in PHP are wrapped with a pair of `{}`.

To implement a `do`...`while`, use a conditional onComplete handler with `onTrue="start" onFalse="next"`. This is equivalent to a `do{} while($condition)` loop.

To implement a `while`, use a conditional onStart handler with `onTrue="next" onFalse="complete"` and the onComplete handler `<always action="start">`.