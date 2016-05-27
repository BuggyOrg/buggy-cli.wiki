Buggy Specification **Draft**. Last updated: 2016/05/27

# Buggy

Buggy is a data flow transformation system based on a CSP [1,2] semantic. The basic input type is a graph that:

- is directed,
- has a hierarchical structure (i.e. it is a compound graph),
- has input and output ports for every node.

This graph has *normal* edges (simply called edges) that carry the data. For those edges the following must hold:

- They always connect an output port to an input port. The direction always points from output ports to input ports
- They do not induce cycles in any way in the graph.

Furthermore there are *special* edges that go from nodes to other nodes (not from ports). They will be explained later in this document.

## Graph format

The graph format is based on [graphlib](https://github.com/cpettitt/graphlib).

## Nodes

Nodes are classified as **atomic** nodes or **compound** nodes. Both have an id as well as input and output ports.

# Special Nodes

Aside from normal atomics there are a few special atomic nodes that have a special semantic or are treated differently by Buggy.

## Lambda functions

Lambda functions pass functions as data. Those functions are encoded as sub graphs inside of the lambda function. A lambda function is, in this sense, similar to a compound node. But it only has one child and this child is never connected to the lambda function itself. It is contained inside of the lambda node.

# References

[1] Hoare, Charles Antony Richard. Communicating sequential processes. Springer New York, 1978.  
[2] https://en.wikipedia.org/wiki/Communicating_sequential_processes