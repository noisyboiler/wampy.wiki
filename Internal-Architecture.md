# How wampy works (this page is WIP)

**wampy** models **WAMP** concepts as distinct Python classes, i.e. **Peers**, **Sessions**, **Roles**, **Messages** and **Transports**, and then passes **WAMP** messages through these layers, either synchronously (when it can) or via a queue when between green thread workers.

For contributors, the Client Peer base class is the way into the code. It is designed to be as dumb as possible (but I'm not suggesting you are!) and it has only knowledge of the parameters it's instantiated with and then the **WAMP Session** it starts using them. It is intended to be _subclassed_ by 3rd party applications which should then implement methods decorated with WAMP roles. The Client will then REGISTER these roles using the private  `register_roles` method.

Registration of Roles is a part of the WAMP protocol. **wampy** looks for methods decorated with Roles once a Session has begun, and does this by inspecting your application class at runtime. `register_roles` will only be called once your app receives the WELCOME message from a Router.

The Client object is *not* part of **wampy's** WAMP implementation - that is in the **MessageHandler**. The Client is just a dumb wrapper to subclass and use as simply as possible, wherever possible.

## Begin a New Session

...

## Send a Message

...

## Receieve a Message

...
