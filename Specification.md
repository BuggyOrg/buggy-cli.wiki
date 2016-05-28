# Preliminaries

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this
document are to be interpreted as described in
[RFC 2119](http://tools.ietf.org/html/rfc2119).

Buggy Specification **Draft**. Last updated: 2016/05/27

# Buggy

Buggy is a data flow transformation system based on a CSP [1,2] semantic.
The basic input type is a graph that:

- is directed,
- has a hierarchical structure (i.e. it is a compound graph),
- has input and output ports for every node.

This graph has *normal* edges (simply called edges) that carry the data.
For those edges the following must hold:

- They must connect an output port to an input port. The direction must
  points from output ports to input ports
- They must not induce cycles in any way in the graph.
- Edges must not cross hierarchy borders. The only way to pass data
  into another hierarchy level is through ports.

Furthermore there are *special* edges that go from nodes to other nodes
(not from ports). They will be explained later in this document.

## Data format

Information in the Buggy system is always encoded as JSON documents.

## Graph format

The graph format is based on [graphlib](https://github.com/cpettitt/graphlib).

## Nodes

Nodes are classified as **atomic** nodes or **compound** nodes. Both have
an id as well as input and output ports. Nodes represent the implementation
of some concept with the following distinction:

**Atomic**: Those nodes are the basic building blocks of every program.
**Compound**: These are nodes that have a graph as their implementation.
  This graph must follow the same conditions as discussed above.

The hierarchical structure is induced by the compound nodes and there
implementation. The distinction bewteen an atomic and compound node is
made by the `atomic` flag. A compound node is required to have an
`implementation` field.

```json
{
  "id": "atomicNode",
  "inputPorts": {},
  "outputPorts": {},
  "atomic": true
}
```

```json
{
  "id": "atomicNode",
  "inputPorts": {},
  "outputPorts": {},
  "atomic": false,
  "implementation": {
    "nodes": [],
    "edges": []
  }
}
```

It is possible to define a SemVer version for each node as `version`.

# Special Nodes

Aside from normal atomics there are a few special atomic nodes that have
a special semantic or are treated differently by Buggy.

## References

Every implementation can contain references to nodes. These are simply
short aliasses to those nodes.

## Lambda functions

Lambda functions pass functions as data. Those functions are encoded as
sub graphs inside of the lambda function. A lambda function is, in this
sense, similar to a compound node. But it only has one child and this
child is never connected to the lambda function itself. It is contained
inside of the lambda node.

# References

[1] Hoare, Charles Antony Richard. Communicating sequential processes.
    Springer New York, 1978.  
[2] https://en.wikipedia.org/wiki/Communicating_sequential_processes