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
* **Method**: Is the latest node of the path
* **Path**: Is the remaining of the path that is left after removing the *method*
* **Params**: Object with the parameters informed in this request
* **Prio**: In case that more than one task is pending to be handled, the one with higher priority will be served first. If all tasks in the queue have the same priority, order is not ensured.
* **Detach**: 
* **User**: User requesting the task
* **Tags**: Metadata related to the user

Channels / Topics
=================

Pipes
=====

Locks
=====

Hooks
=====