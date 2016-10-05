What is nxctl?
==============
nxctl is command line tool develop to interact with Nexus. It not only allows you to perform administrative actions but also you can interact with running services using RPC or Pub/Sub methods as we will see in the example.

Download
========
Sources for the command line can be found here:

https://github.com/nayarsystems/nxctl/

And you can fetch a binary release from: 

https://github.com/nayarsystems/nxctl/releases

Help
====

```
$ nxctl -h
usage: cli [<flags>] <command> [<args> ...]

Nexus command line interface

Flags:
  -h, --help                     Show context-sensitive help (also try --help-long and --help-man).
  -s, --server="127.0.0.1:1717"  Server address.
  -t, --timeout=60               Execution timeout
  -u, --user="test"              Nexus username
  -p, --pass="test"              Nexus password

Commands:
  help [<command>...]
  shell
  login <username> <password>
  push <method> [<params>...]
  pull <prefix>
  list [<flags>] [<prefix>]
  pipe
    read
    open <pipeId> <data>...
  user
    create <username> <password>
    delete <username>
    passwd <username> <password>
    list [<flags>] [<prefix>]
    kick <prefix>
    reload <prefix>
  sessions
    list [<flags>] [<prefix>]
    kick <connId>
    reload <connId>
  nodes [<flags>]
  tags
    set <user> <prefix> [<tags>...]
    setj <user> <prefix> <json {tag:value,...}>
    del <user> <prefix> <tags>...
  template
    add <user> <template>
    del <user> <template>
    list <user>
  topic
    sub <pipe> <topic>
    unsub <pipe> <topic>
    pub <topic> <data>...

```

Example
=======
Following commands must be launched in different terminals, as some of these actions are block until their counterparty is triggered.

Hello World
-----------
*Pull*:
```
$ nxctl -u root -p root pull demo
2016/10/05 13:13:46 Logged as root
2016/10/05 13:13:46 Pulling demo
...
{
  "Path": "demo.",
  "Method": "hello",
  "Params": {},
  "Prio": 0,
  "Detach": false,
  "User": "root",
  "Tags": {
    "@admin": true
  }
}
[R]esult or [E]rror? r
Result: Hi there!
```

*Push*:
```
$ nxctl -u root -p root push demo.hello
2016/10/05 13:13:49 Logged as root
...
2016/10/05 13:13:55 Result:
Hi there!
```

Hello World - Topic version
---------------------------



Creating users
--------------
```
$ nxctl -u root -p root user create demo demo
2016/10/05 13:18:02 Logged as root
2016/10/05 13:18:02 Creating user "demo" with password "demo"
2016/10/05 13:18:02 OK
```
