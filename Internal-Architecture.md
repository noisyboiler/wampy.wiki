# How wampy works (this page is WIP)

**wampy** models **WAMP** concepts as distinct Python classes, i.e. **Peers**, **Sessions**, **Roles**, **Messages** and **Transports**, and then passes **WAMP** messages through these layers either synchronously (when it can) or via a queue, when over green thread workers.

The Client Peer base class is designed to be as dumb as possible, having knowledge only of the WAMP Session. It is then intended to be _subclassed_ by applications, which should add methods decorated with WAMP roles. The Client will then REGISTER these roles.

Registration of Roles is a part of the WAMP protocol. wampy looks for methods decorated with Roles once a Session begins, and does this by inspecting your application class at runtime.


## Begin a New Session

...

## Send a Message

...

## Receieve a Message

...
