Introduction
============

During this tutorial we will cover how to quickly get Nexus set up and running and explore the basics of Nexus administration.

Setup
=====

The quickest way to get an instance of Nexus is using the official Docker image available in docker hub:

    docker run -p 80:80 -p 1717:1717 -ti --name nexus -d nayarsystems/nexus -l http://0.0.0.0:80 -l tcp://0.0.0.0:1717

This will download and launch the docker image, and will attach to ports 80 (websocket) and 1717 (tcp) of the host box. If you have previously downloaded this image and want to ensure that you're up to date, execute these commands before the previous one:

    docker rm -f nexus
    docker pull nayarsystems/nexus

First RPC call
==============

nxctl is the command line tool for Nexus and it allows you to not only perform administration tasks for Nexus, but to listen or launch RPC calls. If you have not downloaded the standalone installation, you can use the one included in the docker image. To do so, you'll have to execute an sh inside the container using: 

    docker exec -i -t nexus /bin/sh

First of all let's open a terminal and listen for RPC calls on path "nexus.srv.hello" (for the simplicity of this tutorial, we will use default nexus credentials):

    nxctl pull -u root -p root nexus.srv.hello

Now let's trigger an RPC request to that service from a different terminal:

    nxctl push -u root -p root nexus.srv.hello.hi text:"Hello world!"

This will be the output from the pulling point of view:

    # nxctl pull -u root -p root nexus.srv.hello
    2016/07/20 06:41:11 Logged as root
    2016/07/20 06:41:11 Pulling nexus.srv.hello
    {
      "Path": "nexus.srv.hello.",
      "Method": "hi",
      "Params": {
        "text": "Hello world!"
      },
      "Prio": 0,
      "Detach": false,
      "User": "root",
      "Tags": {
        "@admin": true
      }
    }
    [R]esult or [E]rror? r
    Result: Hi there!
    # 

And this what you'll see in the pushing side:

    # nxctl push -u root -p root nexus.srv.hello.hi text:"Hello world!"         
    2016/07/20 06:41:21 Logged as root
    2016/07/20 06:41:28 Result:
    Hi there!
    # 

There we go! our first Nexus RPC call. But what really happened here?
* First of all, we're using Nexus command line to directly interact with nexus, both for pushing (triggering an RPC request) and for pulling (fetching any pending RPC requests)
* We've used default credentials: root user, which as you've may guessed, is the administrator user
* Both the push and the pull are using a hierarchical looking string: _nexus.srv.hello_ is a Nexus path and _nexus.srv.hello.hi_ is the reference to fully qualified Nexus method
* During push we've set a text parameter for the _hi_ method with value "Hello world!"
* Finally, in the pulling side, after receiving the request, the command line is asking us how to reply: we've indicated we want to reply successfully with "Hi there!", sending that string to the pushing side

More about nxctl
================

So far, we've only dealt with the command line - in further more advanced tutorials, we'll show examples on how to interact using the different available Nexus client APIs - so let's have a deeper look into what it can do:

**_TODO_**
