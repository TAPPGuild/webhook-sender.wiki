Welcome to the webhook-sender wiki!

The best place to start learning about webhook-sender is to read the [Requirements](https://github.com/deginner/webhook-sender/wiki/Requirements), [Functional Spec](https://github.com/deginner/webhook-sender/wiki/Functional-Spec), and [Design Spec](https://github.com/deginner/webhook-sender/wiki/Design-Spec).

# Roadmap

### MVP (v 0.1.0)

Automatically send webhooks registered in a local SQL database. Should retry once a minute until a 200 status is received.

### CLI (v 0.2.0)

In this version the CLI should be completed, showing the status and allowing control of individual and groups of webhooks.

 + [ ] Show number of pending webhooks
 + [ ] Show details of specific webhook
 + [ ] Cancel a webhook
 + [ ] Submit a new webhook

### Faster (v 0.3.0)

In this version, a dedicated process should be set up to manage the sending in real time, rather than once a minute. This will drop the average first delivery time by 30 seconds on average.
