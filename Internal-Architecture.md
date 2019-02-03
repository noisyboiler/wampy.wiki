# How wampy works (this page is WIP)

**wampy** models **WAMP** concepts as distinct Python classes, i.e. **Peers**, **Sessions**, **Roles**, **Messages** and **Transports**, and then passes **WAMP** messages through these layers, either synchronously (when it can) or via a queue when between green thread workers. Either way, it is managed by an abstracted **MessageHandler**.

The **MessageHandler** is _pluggable_, meaning any other application or library can exploit **wampy**.

**And yes**: async networking is driven by green threads and _not_ asyncio. There are **good** reasons for this.

## A wampy Client

For contributors wanting to _read_ their way into **wampy**, the Client Peer base class is the route into the codebase. This class is designed to be as dumb as possible (but I'm not suggesting you are!) and it has only knowledge of the parameters it's instantiated with and then the **WAMP Session** it inevitably starts. It is fundamentally intended to be _subclassed_ by 3rd party applications, which must implement methods decorated with WAMP roles to be useful. The Client will then `REGISTER` these roles using the private  `_register_roles` method. The Client used on its own is _pointless_.

Registration of Roles is a part of the **WAMP** protocol. **wampy** looks for methods on the Client that are decorated with Roles once a **Session** has begun and does this by inspecting your application class instance at runtime. `_register_roles` will only be called once your app receives the `WELCOME` message from a **Router**.

The Client object is *not* part of **wampy's** WAMP implementation - that is in the **MessageHandler**. The Client is just a dumb wrapper of everything to subclass.

## Begin a New Session

...

## Send a Message

...

## Receieve a Message

...
