# How wampy works

**wampy** models WAMP concepts as distinct Python classes, e.g. Peers, Session and Transport, and then passes WAMP messages through these layers either directly, or via a queue - but always over green thread workers.

## Send a Message

....

