## Starting out

``[ApiVersion(major, minor, build, revision)]`` on the class object needs to be set to 0.3. 

The ``virtual`` variables for use of ``override`` are as follows:

* public Version Version
* public char CommandChar
* public string Name
* public void Initialize()
* public void Dispose()

## Events

The API works through use of .NET events. There are five of these contained in the class ``ChatRoom``:

* PingEvent
* UserJoinEvent
* UserLeaveEvent
* RawReceivedEvent
* MessageReceivedEvent
* AllCommandEvent

Notably, the ``RawReceivedEvent`` is the event used for writing custom IRC data handling not included in the other events.

Each event has a handler that contains specific variables, such as ``Username``, ``Message``, ``CommandName`` and so on.

The ``PingEvent`` is raised when IRC pings the chat bot client, which happens intermittently.

## Sending chat and IRC messages

When seeking to have the bot send an IRC chat message, the method for this is: ``ChatRoom.SendMessage(string message)``.

For sending messages straight through to the StreamWriter -- basically to send an IRC command -- the method for that is: ``ChatRoom.SendMessageRaw(string message)``.

For more details: [Sending Messages](https://github.com/ReDuzed/Trotbot-API-Wiki/wiki/Sending-Messages)