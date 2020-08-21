Hertek Connect is largely _event driven_. This means you don't have to poll for any status changes, we'll deliver them to you when they happen. It's a _"you don't call us, we'll call you"_ kind of thing.

# Webhook

A webhook is a notification that is delivered to you through an HTTP endpoint you supply. You can manage these endpoints per installation through the Hertek Connect API. That way you can programatically enable/disable endpoints as you see fit. 

When an event happens, we'll post a message in JSON to the URL endpoint you defined. 

If you want to give these notification a try without creating a webhook endpoint just yet, we can recommend [HookBin](https://hookbin.com). HookBin allows you to receive webhook notifications. Make sure to create a **private** HookBin, as your notifications may contain sensitive information about your installation and elements. 

 * TODO: Link to definitive Hertek Connect Webhook API docs

Hertek Connect provides a REST API to manager your webhooks. They're defined per installation. If you want to receive notifications for multiple installations, you need to create a webhook for each of them. Additionally, webhooks are scoped to your account. This means you will not see the webhooks defined by any other integrator account on that same installation.

Each webhook contains an `endpoint`, which should be a valid URL. It may include URL parameters if necessary. When we fire a notification, we will perform an HTTP POST request to this URL with a JSON body containing the notification:

TODO: Definitive webhook payload has not yet been determined.

```json
{
}
```

# Webhook Events

In the REST API you will see each webhook has an `events` attribute. We will keep track of each attempt to deliver a webhook notification and store the results of that as `events`. The event does not include the original notification, but it will show if the HTTP POST request was successful or not, and provide some additional information that can help you troubleshoot any issues you might have. 

# Webhook API

The Hertek Connect REST API for webhook is described in excruciating detail at [TODO](#). 

# Testing webhooks

To facilitate testing of your webhook endpoint, we provide an endpoint in the Hertek Connect REST API that will trigger a test notification on the specified webhook. You can use this in combination with [HookBin](https://hookbin.com) to give webhooks a first try. 

# When things go wrong

Although webhook notifications are very robust, it may happen that a notification cannot be delivered to your endpoint. To manage this risk, we've implemented two counter measures:

 1. We will retry delivering the webhook 3 times with an interval of a few seconds. Each of these attempts will be logged as an `event`. 
 2. If, after 3 attempts, we are not successful in delivering the notification to your endpoint, we give up, and will sent out an email to the address associated with your integrator account about this issue. 