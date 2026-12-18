# Nodoplex

Nodoplex is a server that records the work on a product as a directed acyclic graph. Each item of work is a Node, and each relationship between 2 Nodes is a directed Edge. For each product, Nodoplex also keeps a Changefeed: a log of the changes to the graph.

This repository holds the specifications in [`specs/`](specs/), which don't depend on any technology stack:

- [`00_mental-model.md`](specs/00_mental-model.md): the concepts
- [`01_base-specification.md`](specs/01_base-specification.md): the rules, the steps of each operation, and the error codes

An implementation builds against an extended specification, which extends the base specification for one technology stack.

## Types

Each Node except a Product has at least one Parent, of the Type one level up:

```
Product <- Vision <- Goal <- Feature <- Requirement <- Task <- SubTask
```
