What is Nexus?
==============
Nexus is an asynchronous lightweight message broker. It allows two (or more) different non-connected components to interchange data between them.

It supports different communication paradigms:

* RPC: where the listener waits for the sender to trigger an execution, and the sender waits for a response for the message.
* Pub/Sub: where the sender does not care about any response caused by the message.

How does it work?
=================

Nexus is backed by RethinkDB, which implements a reactive paradigm, being the foundation for all Nexus realtime capabilities. 

How does it compare to other RPC/Messaging systems?
===================================================

Currently there are quite a few message broker solutions in the market, so, why did we develop Nexus?

The main characteristic of Nexus is that its protocol is based in JSON-RPC, using different channels to connect to the broker (WebSocket, TCP, HTTP and the SSL variations of them), making it platform agnostic, as today any platform is capable of using any of these channels and speak JSON.

Supported languages
===================

Nexus is develop in GoLang, but we have implemented client layers for other languages, so the developer does not need to worry about protocol details, using a high level abstraction to interoperate with any other software, no matter the language the other peer is implemented in.

The reference implentation for the client layers is implemented in GoLang, and usually this will be the one with one step forward, and the rest will be catching up.

Here you will find the reference API: https://github.com/jaracil/nexus/blob/master/API.md

GoLang
------

* Client: https://github.com/nayarsystems/nxgo
* Sugar: https://github.com/nayarsystems/nxsugar-go

Python
------

* Client: https://github.com/jaracil/nxpy
* Sugar: github.com/nayarsystems/nxsugar-py

Javascript
----------

* Client: https://github.com/nayarsystems/nxjs

Java
----

* Client: 
