A UiNode is a step in the [[libkinetic flow|Flow]]. The lifecycle of a UiNode is like this:
- Start: The node's `<onStart>` controllers are called.
  - They may bring the node to the completion state directly.
  - They may bring the node to the post-completion state directly, determining the next node to execute.
  - They may create variables at the node scope.
- Execution: The node executes normally.
- Completion: The node's `<onComplete>` controllers are called.
  - They may determine the next node to execute.