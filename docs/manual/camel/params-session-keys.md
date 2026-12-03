---
title: Params and Session Keys
description: How params and session keys work within the FF + Camel integration
---

# Params and Session Keys

## Camel Pipes

### params

The Camel Pipes will automatically copy [Params](../configuration/values#param-element)
into the `Exchange` within Camel
as [ExchangeVariable](https://camel.apache.org/manual/variables.html#_getting_and_setting_variables_from_java_api)s.
The `Exchange` is an interface that is supposed to represent a message exchange in
Camel. See [this](https://camel.apache.org/manual/exchange.html) for more info.

### Session Key

All the params will be put into the `ExchangeVariableRepository` with the param
name with "frank-" prepended to it as the variable name and the param value as the variable value.
When the message processing goes back to FF the Exchange variables will be put
in a map with the variable names stripped of their leading "frank-" as the keys
and the variable values as the map values. This map will be put in the `PipeLineSession`
as a session key with the name "camel".

## CamelListener

The `CamelListener` will also copy `Exchange` variables with names starting with
"frank-" to the `PipeLineSession` [just as the Camel pipes](#session-key).

## Example

Set `Param` with fixed value.
```xml
<EchoPipe name="contentType" getInputFromFixedValue="hi">
    <Param name="name" value="SOME VALUE"/>
</EchoPipe>
```

Read param value as exchange variable and set to message body to it.
```xml
<route>
    <from uri="direct:in"/>
    <setBody><variable>frank-name</variable></setBody>
    <to uri="mock:result"/>
</route>
```

Get "name" value from map in "camel" session key.
```xml
<ReplacerPipe getInputFromFixedValue="?{}">
    <Param name="name" sessionKey="camel.name"/>
</ReplacerPipe>
```
