### Get Command from Chat Message

Usually this could be done by checking the first input in the chat message manually. However there are three methods. ``HasCommand`` checks if a command exists via a string input; ``GetCommand`` checks if a chat message starts with a command; ``GetCommandFromRaw`` checks if a command starts from a chat message using raw IRC input.