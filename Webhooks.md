Hertek Connect is largely _event driven_. This means you don't have to poll for any status changes, we'll deliver them to you when they happen. It's a _"you don't call us, we'll call you"_ kind of thing.

# Webhook

A webhook is a notification that is delivered to you through an HTTPS endpoint you supply. You can manage these endpoints per installation through the Hertek Connect API. That way you can programmatically enable/disable endpoints as you see fit. 

When an event happens, we'll post a message in JSON to the URL endpoint you defined. 

## Managing webhooks

You can manage your webhooks through the Connect Link REST API. This makes it easy to manage webhooks from your own software. You can 
find details information about this REST API in the [Hertek Connect Link API Specification](https://api.hertekconnect.nl/api-docs/swagger-ui/index.html?configUrl=/api-docs/swagger-config#/Webhooks).

## Security

Security is important. There are two things to keep in mind when developing webhook endpoints:

 1. You _must_ use a SSL/TLS secured endpoint. Unencrypted HTTP endpoints are not supported. 
 2. You can specify your own `token` for each webhook you create. This token will be sent with each request as bearer token. This means you will see an HTTP Header like: `Authorization: bearer <your token>`. It's highly recommended that you validate this token when you receive a notification. 

## Payload

The body of the POST request to your endpoint will contain a JSON encoded payload with the following format and data:

```json
{
  "element": {
    "id": 2545,
    "name": "KANTOOR 3.47",
    "status": "NORMAL",
    "statusCategory": "DISABLEMENT",
    "deviceType": "SWITCH (MONITORED)",
    "node": 1,
    "loop": 1,
    "address": 24,
    "subAddress": 0,
    "analogValue": null,
    "zoneId": 80,
    "zoneNumber": 1,
    "zoneName": "BEGANE GROND",
    "installationId": 331
  },
  "zone": {
    "id": 80,
    "name": "BEGANE GROND",
    "number": 1,
    "statusCategory": "DISABLEMENT",
    "nrOfElements": 116
  },
  "installation": {
    "connectId": "000xxxxx",
    "id": 331,
    "name": "The Office",
    "address": "Teststraat 1",
    "postcode": "1234 RR",
    "city": "Lutjebroek",
    "usageFunction": "OFFICE",
    "externalReference": "Basis gebouw 11223",
    "statusCategory": "DISABLEMENT",
    "serviceOrganisation": {
      "name": "Onderhoudsorganisatie",
      "id": 4
    },
    "customerOrganisation": {
      "id": 10,
      "name": "Klantorgansiatie"
    }
  },
  "createdAt": "2020-09-03T14:01:07.298199Z"
}
```

## Testing

If you want to give these notification a try without creating a webhook endpoint just yet, we can recommend [HookBin](https://hookbin.com). HookBin allows you to receive webhook notifications and log the data contained in it. Make sure to create a **private** HookBin, as your notifications may contain sensitive information about your installation and elements. 

Hertek Connect provides a REST API to manager your webhooks. They're defined per installation. If you want to receive notifications for multiple installations, you need to create a webhook for each of them. Additionally, webhooks are scoped to your account. This means you will not see the webhooks defined by any other integrator account on that same installation.

The payload for tests is much simpler:

```
{ "status": "TEST" }
```

# Webhook Events

In the REST API you will see each webhook has an `events` attribute. We will keep track of each attempt to deliver a webhook notification and store the results of that as `events`. The event does not include the original notification, but it will show if the HTTP request was successful or not, and provide some additional information that can help you troubleshoot any issues you might have. 

# When things go wrong

Although webhook notifications are very robust, it may happen that a notification cannot be delivered to your endpoint. To mitigate this risk, we've implemented two counter measures:

 1. We will retry delivering the webhook 5 times over the timespan of a few seconds.
 2. If, after 5 attempts, we are not successful in delivering the notification to your endpoint, we give up. We will log our attempts and sent out an email to the address associated with your integrator account about the issue. 