# Channels
The biggest aspect of Strings is the channels feature.  
There are 7 types of channels, but for typical player chatting only 3 types are used.

Common Channel types:
* StringChannel
* WorldChannel
* Proximity

Each of these channels works in a slightly different way.

## Commonalities
All individual channel settings are found in `channels.yml`.
All of these channels share the following things in common:

* Chat Formatting
  Each channel's chat formatting can be configured.  
  The format can be whatever you want, as long as the placeholders {displayname} and {prefix} are used.