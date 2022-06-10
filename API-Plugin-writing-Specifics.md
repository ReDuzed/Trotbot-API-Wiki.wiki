## Events

The API works through use of .NET events. There are five of these:

* PingEvent
* UserJoinEvent
* UserLeaveEvent
* RawReceivedEvent
* MessageReceivedEvent
* UserCommandEvent

Notably, the ``RawReceivedEvent`` is the event used for writing custom IRC data handling not included in the other events.

Each event has a handler that contains specific variables, such as ``Username``, ``Message``, ``CommandName`` and so on.

The ``PingEvent`` is raised when IRC pings the chat bot client, which happens intermittently.

## Sending chat and IRC messages

When seeking to have the bot send an IRC chat message, the method for this is: ``SendMessage(string message)``.

For sending messages straight through to the StreamWriter -- basically to send an IRC command -- the method for that is: ``SendMessageRaw(string message)``.