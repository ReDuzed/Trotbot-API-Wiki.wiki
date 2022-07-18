## All (IRC) messages
To add other IRC functionality through a plugin, there is ``ChatRoom.Instance.SendMessageRaw(string)``. This is basically ``ChatRoom.Instance.SendMessage(string)``, just that SendMessage prefixes **PRIVMSG #** to it in order to send the string as a message to chat.

An example of another IRC message is **LEAVE** to exit the current chat.

## Chat messages
As stated above, using ``ChatRoom.Instance.SendMessage(string)`` sends something directly to the chat.