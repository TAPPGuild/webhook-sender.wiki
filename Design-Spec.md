### Database

To maximize cross-compatibility, SQLAlchemy should be used to interface with the DB layer. This will let users choose their own SQL database from the most popular options.

Only a single table is needed, to describe webhooks to send. It's SQLAlchemy model is shown below.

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

### Sending Requests

Sending requests will be done using the `requests` module, and will always use POST. It is assumed that any response code other than `200` is a failure, and subsequently the webhook will be marked for retry in the future. The time to retry should be the last retry period multiplied by the configuration setting `MULTIPLIER`. The maximum number of retries can be specified with the configuration setting  `RETRIES`.

### CLI

For the CLI, Argparse should be used, to make a pretty help menu. The expected functionality will be:

 + [ ] Show number of pending webhooks
 + [ ] Show details of specific webhook
 + [ ] Cancel a webhook
 + [ ] Submit a new webhook

The commands should follow a two-tiered structure. Examples of the desired command structure:

```
> webhook add message url --retryat=140000000 --attempts=0
> webhook cancel id
> webhook status
> webhook status id
```

Responses TBD.