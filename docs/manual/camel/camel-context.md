---
title: CamelContext
description: The role and place of CamelContext within Frank!Framework
---

# CamelContext

The CamelContext is the core component of Apache Camel, you can view it as the
"Camel runtime". CamelContext is used within Frank!Framework to make the Camel
integrations work. You should be aware of some things about how CamelContext works
within FF, if you want to use Camel in your integrations. Read the following for
more...

## Adapter wide CamelContext

Because each `Adapter` in FF is supposed to be a standalone part of a Frank
(a FF configuration), we decided that it may be a good idea to give each `Adapter`
it's own individual `CamelContext`. This means that all Camel pipes and listeners
in an `Adapter` use the same instance of `CamelContext`.

This allows you to, for example, only load the needed Camel routes through a
`CamelListener` and also use those routes in the Camel pipes, given they are in
the same adapter as the `CamelListener`.

You can also do the opposite: load the routes though a `CamelPipe` and use them
in a `CamelListener`. But beware: Pipes are loaded before Listeners, so if your
listener depends on something loaded through a pipe it may cause issues. In such
case you should load the needed routes through the listener.

## Other things you may need to know

That was pretty much everything you should know, but for some Camel related things
you may need to know more about CamelContext specifically. For that you should
read the (offical) Camel documentation.
