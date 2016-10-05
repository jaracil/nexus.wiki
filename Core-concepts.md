Paths
=====
Every component in Nexus is organized in a tree structure, and the string resulting of joining (with dots) every node of the tree within the way from root to target node is called a *path*:

If we want to know the path to **hello_world** node in the following tree:

```
nexus
├─ demo
│  └─ hello_world
└─ ...
```

It would be: **nexus.demo.hello_world**

Paths are one of the most important concepts of Nexus as the many of its characteristics rely on their hierarchical structure.

Tasks
=====
A Task is JSON structure interchanged between two parties during an RPC exchange. It has the following structure:

```
{
  "Path": "nexus.demo.",
  "Method": "hello_world",
  "Params": {},
  "Prio": 0,
  "Detach": false,
  "User": "root",
  "Tags": {
    "@admin": true
  }
}
```

* Path:
* Method:
* Params:
* Prio:
* Detach:
* User:
* Tags:

Channels / Topics
=================

Pipes
=====

Locks
=====