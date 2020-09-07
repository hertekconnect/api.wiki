This pages gives you a high level overview of different entities present in the Hertek Connect Link API. 

In order to understand different attributes for each entity, knowledge about Hertek Fire Panels can be useful. 

_TODO: Create a diagram_

## Installation and Nodes

An installation refers to a single fire panel installation. An installation may physically be comprised of multiple panels (nodes) linked together. Sometimes, the panel is connected with a BMI, which is also identified as a node. 

If your installation is configured for this, each node will send periodical status messages about it's current state. The API provides you with this data if it's available.

### Connection Status

If your panels is configured to send node status messages, Hertek Connect will be able to determine if your panel is sending data properly or not. This is reflected in the `connectionStatus` attribute for installation. There are three states for this field:
 
 * `UNKNOWN` - if we don't receive node status messages, or if we can't be sure about the connection status just yet.
 * `OK` - if all nodes have checked in with Hertek Connect recently and are operating at access level 1 or 2. 
 * `FAULT` - if one ore more nodes have not checked in recently or if one or more panels are at access level 3 (which means they will not send _any_ status updates to Hertek Connect). 

## Zones

`Installation has many zones`.

Each installation contains elements grouped into zones. These zones are defined on the fire panel and reported as-is in Hertek Connect. 

## Elements

Every element belongs to a `zone`. An element can be anything: alarm button, smoke detector, visual or audible alarm, etc. Specifics about element status, device type, etc. can be found in the [README](https://github.com/hertekconnect/api/blob/master/README.md)

## Webhook

A `webhook` defines and endpoint and token for a specific installation. When an element status change occurs, a payload will be posted to the endpoint. Specifics can be found under [[Webhooks]].

## WebookEvent

A WebhookEvent indentifies the result after executing a webhook. Also see [[Webhooks]] for more information.