_**This page is a work in progress**_

# Design: Flow Manipulation API

## Purpose

Purpose of Flow Manipulation API is to extend functionality of Node-RED flow editor / runtime via unified interface for translating or modifying a flow definition.

## Use Cases and Requirement

### Inactivate all debug node in one click
#### Case description
In a flow development, a developer frequently uses debug nodes to check
messages emitted from nodes.
When development is finished, we have to disable or eliminate debug output.
However, it take time to effort to do it by hand.

<img alt="case-debugnode" src="/uploads/d62cd5e35de95b651070576af5171374/case-debugnode.png" width=500>

#### Requirements
- In Editor:
  - Interface for search nodes that satisfy some condition.
  - Interface for retrieving node's properties and modifying it.
  - Interface for adding button or menu item to execute bulk operation.

### Deploy to multiple Node-RED runtime
#### Case description
To increase capacity of flow processing, we could use multiple runtime for
single flow execution.  When a flow is deployed from editor,
deployment handler modifies the flow and distribute it appropriately
among runtimes.

<img alt="case-multiruntime" src="/uploads/81546f9b8adf4b42151150e99c441927/case-multiruntime.png" width=500>

#### Requirements
- In Runtime:
  - Interface for insert a hook in deployment handler to call additional function.
  - Interface for create new flow instance for distribution.
  - Interface for insert new nodes to the flow for communicate between runtimes.


### Use Editor in Other Systems
#### Case description
Node-RED's flow editing facility makes programming easier.
If we can use Node-RED editor to write a program runs on another platform,
we could increase productivity.

<img alt="case-otherruntime" src="/uploads/0bc75cdcaa2ec0767965de01fb89a92e/case-otherruntime.png" width=500>

#### Requirements
- In Editor or runtime
  - Interface for CRUD operation for flow and contained nodes to create an abstruct syntax tree from flow definition.
  - Transpile a flow definition to another configuration file or a program written in another language.


### Generate flow from Other Configration/Definition Language
#### Case description
For integrate IoT things to Node-RED, we can use interface description Languages to
automatically generate stub to interact things.
For example, W3C Web of Things uses "Thing Description", and OCF uses "Swagger/OpenAPI"
for describe interface of Things.

<img alt="case-generation" src="/uploads/cd590f61194dd039c4e27158bd82439b/case-generation.png" width=500>

#### Requirements
- In external systems
  - create Node-RED flow definition object in a program.
  - write out flow.json file that contains skelton flows for interact with things.

## API Overview

### Type of APIs

<img alt="flow-api" src="/uploads/b007b73ebc73bcc03f16467167f194df/flow-api.png" width=500>

- JavaScript API on Node-RED Editor(JS API(Editor))
  - Create/Read/Update/Delete a flow in editor
- Web API on Node-RED Runtime (Web API)
  - Create/Read/Update/Delete a flow in runtime
  - Deploy handler for modifying deploy behaviour 
- JavaScript API on Node-RED Runtime (JS API(Runtime))
  - Create/Read/Update/Delete a flow in runtime
  - Export/Import a flow in well-defined format
- JavaScript API on npm module for other systems (JS API(External))
  - Create/Read/Update/Delete a flow
  - Export/Import a flow in well-defined format

### Flow Model

It can be based on [Design: Flow file format v2](https://github.com/node-red/node-red/wiki/Design%3A-Flow-file-format-v2).

### Basic Operations

_To be determined_

### Bulk Operations

_To be determined_

### Utility Functions

_To be determined_

## Related works

- [Design: Flow file format v2](https://github.com/node-red/node-red/wiki/Design%3A-Flow-file-format-v2)

- [Design: Runtime Editor Split](https://github.com/node-red/node-red/wiki/Design%3A-Runtime-Editor-Split)

## Appendix

- Existing Flow-related functions(_To be described_)

- Flow Manipulation API reference(_To be described_)


