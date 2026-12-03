---
title: CamelEndpointPipe
description: The role and place of CamelContext within Frank!Framework
---

# CamelEndpointPipe

This pipe is a little more "technical". This one allows you to directly send
messages to a CamelEndpoint without the specially made `FrankComponent` for
integrating FF with Apache Camel.

For the rest it has the same behaviour as the `CamelPipe`.

You can see this as a more low level option. Usually you should prefer the
`CamelPipe`, but some more advanced users or developers may desire the
`CamelEndpointPipe`.

## Example

```xml
<Adapter>
	<Receiver>
		... Any kind of listener you want ...
	</Receiver>
	<PipeLine>
		...pipes

		<Pipe
			name="some-pipe-name"
			className="org.frankframework.pipes.CamelEndpointPipe"
			routesSource="{path_to_camel_routes_xml}"
			endpointUri="direct:in" <!-- any kind of endpoint you want -->
		/>

		...pipes
	</PipeLine>
</Adapter>
```
