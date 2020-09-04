This pages gives you a high level overview of different entities present in the Hertek Connect Link API. 

In order to understand different attributes for each entity, knowledge about Hertek Fire Panels can be useful. 

_TODO: Create a diagram_

## Installation

An installation refers to a single fire panel installation. An installation may physically be comprised of multiple fire panels linked together, but this is handled transparently.

## Zones

`Installation has many zones`.

Each installation contains elements grouped into zones. These zones are defined on the fire panel and reported as-is in Hertek Connect. 

## Elements

Every element belongs to a `zone`. An element can be anything: alarm button, smoke detector, visual or audible alarm, etc. Specifics about element status, device type, etc. can be found in the [README](https://github.com/hertekconnect/api/blob/master/README.md)

## Webhook

A `webhook` defines and endpoint and token for a specific installation. When an element status change occurs, a payload will be posted to the endpoint. Specifics can be found under [[Webhooks]].

## WebookEvent

A WebhookEvent indentifies the result after executing a webhook. Also see [[Webhooks]] for more information.