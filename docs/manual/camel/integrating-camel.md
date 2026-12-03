---
title: Integrating with Camel
description: Sending to and receiving messages from Camel
---

# Integrating with Camel

Beware that the `routesSource` attributes are optional, but they may be needed to
load the Camel routes related to components used in a configuration.

Make sure to read [CamelContext](./camel-context.md) before you start building
any integrations with Camel.

## Loading Camel Routes

Camel connects systems, data, etc. by
[routes](https://camel.apache.org/manual/routes.html). For consitency we have
decided to use Camel's
[XML DSL](https://camel.apache.org/components/4.22.x/others/java-xml-io-dsl.html),
because FF integrations are written in XML.

You can write your Camel routes in a file somewhere in your Frank configuration
folder next to your `Configuration.xml` and load it in through a Camel Pipe or
`CamelListener` by means of the `routesSource` attribute. For example:
`<Pipe ... endpointName="camelRoutes.xml" .../>`.

Frank!Framework will then automatically load, start, stop and close the routes.

## Sending to Camel

You can send a message to a Camel route by using the `CamelPipe`. This pipes
accept an `endpointName` name attribute, which indicates which Frank endpoint it
should forward messages to in a Camel route. You can make a Camel route listen for
messages from FF by using a Frank endpoint from the `FrankComponent`. The
`FrankComponent` will be loaded into Camel by FF automatically.

If the `endpointName` is "test" then the endpoint URI in your Camel route should
be `"frank:test"`.

```xml
<Adapter>
	<Receiver>
		... Any kind of listener you want ...
	</Receiver>
	<PipeLine>
		...pipes

		<Pipe
			name="some-pipe-name"
			className="org.frankframework.pipes.CamelPipe"
			routesSource="{path_to_camel_routes_xml}"
			endpointName="{name_of_frank_endpoint_in_camel_route}"
		/>

		...pipes
	</PipeLine>
</Adapter>
```

```xml
<routes xmlns="http://camel.apache.org/schema/xml-io">
	<route>
		<from uri="frank:{name_of_frank_endpoint_in_camel_route}">
		... do whatever you do in a Camel route ...
	</route>
</routes>
```

## Receiving from Camel

Notice that you can send a message to `CamelListener` by using it's name in
in the URI refering to the Frank endpoint.
In this case the name is "camelListenerTwo".

```xml
<routes xmlns="http://camel.apache.org/schema/xml-io">
	<route>
		... do whatever you do in a Camel route ...
		<to uri="frank:camelListenerTwo"/>
	</route>
</routes>
```

```xml
<Adapter>
	<Receiver>
		<Listener
			className="org.frankframework.listeners.CamelListener"
			routesSource="{path_to_camel_routes_xml}"
			name="camelListenerTwo"
		/>
	</Receiver>
	<PipeLine>
		... pipes ...
	</PipeLine>
</Adapter>
```

## Message Context

In FF each message has a context:
[see](https://docs.frankframework.org/docs/manual/configuration/values/#context-keys)

Whenever you send a message through a Camel pipe to a Camel route. The entries
in the Message context will be copied over as headers so you can access them from the Camel
route.

For example you can put the `CONTEXT_KEY` header in the message body like this:
```xml
<route>
	<from uri="frank:in"/>
	<setBody>
		<simple>${header.CONTEXT_KEY}</simple>
	</setBody>
	<to uri="log:info"/>
</route>
```
