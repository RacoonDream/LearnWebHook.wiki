Webhooks allow you to build or set up integrations, such as GitHub Apps or OAuth Apps, which subscribe to certain events on GitHub.com. When one of those events is triggered, we'll send a HTTP POST payload to the webhook's configured URL. Webhooks can be used to update an external issue tracker, trigger CI builds, update a backup mirror, or even deploy to your production server. You're only limited by
 your imagination.
[github_doc](https://docs.github.com/en/developers/webhooks-and-events/about-webhooks#events)

We have added a webhook, Go to Settings->WebHook. This webhook sends payload to azure function app's http trigger function when Gollum event is fired.

Edit 956

Edit for c#