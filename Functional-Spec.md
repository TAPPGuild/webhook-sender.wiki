### Webhook Sending

The main program will read webhooks out of an SQL database, and try to send them to the indicated URL via a POST request. If the receiving server responds with status code 200, it will be considered a success. Otherwise, the request will be retried on an exponentially decreasing frequency.

### Submitting a Webhook

To send a webhook, save it to the `webhook` SQL table in the attached database, with `received=False` and `retryat=<now>`.

The webhook SQLAlchemy model is shown below.

``` Python
class Webhook(Base):
    __tablename__ = 'webhook'
    __name__ = 'webhook'
    id = sa.Column(sa.Integer, primary_key=True, doc="primary key")
    url = sa.Column(sa.String, nullable=False)
    message = sa.Column(sa.String, nullable=False)
    retryat = sa.Column(sa.DateTime(), default=datetime.datetime.utcnow)
    received = sa.Column(sa.Boolean, default=False)
    attempts = sa.Column(sa.Integer, default=0)

    def __init__(self, url, message, retryat=None, attempts=0):
        self.url = url
        self.message = message
        self.retryat = retryat
        self.attempts = attempts
```

### CLI

A CLI will be provided in v 0.2.0 showing the status and allowing control of individual and groups of webhooks.

 + [ ] Show number of pending webhooks
 + [ ] Show details of specific webhook
 + [ ] Cancel a webhook
 + [ ] Submit a new webhook

A help menu must be provided, and commands should follow a two-tiered structure. Examples of the desired command structure:

```
> webhook add message url --retryat=140000000 --attempts=0
> webhook cancel id
> webhook status
> webhook status id
```