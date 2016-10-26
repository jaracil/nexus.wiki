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
  -h, --help             Show context-sensitive help (also try --help-long and --help-man).
  -s, --server=SERVER    Server address.
  -t, --timeout=TIMEOUT  Execution timeout
  -u, --user=USER        Nexus username
  -p, --pass=PASS        Nexus password
  -c, --config=CONFIG    Config filename
      --ignoreapi        Ignore API version check

Commands:
  help [<command>...]
  shell
  login <username> <password>
  push <method> [<params>...]
  pushj <method> <json {param:value,...}>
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
    max-sessions <username> <max>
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
  whitelist
    add <user> <ip>
    del <user> <ip>
  blacklist
    add <user> <ip>
    del <user> <ip>
  topic
    sub <pipe> <topic>
    unsub <pipe> <topic>
    pub <topic> <data>...

```

Environment files
===================

nxctl supports different environment definition files. Those must be stored in one of the following paths:

* /etc/nxctl/
* $HOME
* $HOME/.nxctl 
* $HOME/.config/nxctl 
* $HOME/.local/config/nxctl 
* $HOME/%APPDATA%/nxctl

And must be defined either in JSON or YML formats, defining values for:
* user
* password
* server

Having define some environment files, you can use the *-c* or *--config" command line modifier to specify which environment to use. If you create an environment call *default* (default.json or default.yml), those values will be used by default when no modifier is used.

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
*Pipe creation*
```
$ nxctl pipe read
2016/10/05 11:22:48 Connected to localhost
2016/10/05 11:22:48 Logged as root
2016/10/05 11:22:48 Pipe created: b6a7f085aeea0bfcd1fd0fb3434b024095ab
...
2016/10/05 11:24:56 Got: map[msg:[my first pub] topic:nexus.example.topic] 1
...
2016/10/05 11:24:59 Got: map[msg:[my second pub] topic:nexus.example.topic] 1
```

*Subscriber*
```
$ nxctl topic sub b6a7f085aeea0bfcd1fd0fb3434b024095ab nexus.example.topic
2016/10/05 11:24:50 Connected to localhost
2016/10/05 11:24:50 Logged as root
2016/10/05 11:24:50 OK
```

*Publisher 1*
```
$ nxctl topic pub nexus.example.topic "my first pub"
2016/10/05 11:24:56 Connected to localhost
2016/10/05 11:24:56 Logged as root
2016/10/05 11:24:56 Result: map[ok:true sent:1]
```

*Publisher 2*
```
$ nxctl topic pub nexus.example.topic "my second pub"
2016/10/05 11:24:59 Connected to localhost
2016/10/05 11:24:59 Logged as root
2016/10/05 11:24:59 Result: map[ok:true sent:1]
```

Creating users
--------------
```
$ nxctl -u root -p root user create demo demo
2016/10/05 13:18:02 Logged as root
2016/10/05 13:18:02 Creating user "demo" with password "demo"
2016/10/05 13:18:02 OK
```
