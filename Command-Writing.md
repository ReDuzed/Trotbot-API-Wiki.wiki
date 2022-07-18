## Writing a Command

Writing commands is streamlined with the use of the ``ChatRoom.AddCommand(...)`` method. This method returns a ``Command`` object which is useful for command-specific events using ``OnCommandEvent``. The ``AddCommand(...)`` method has a few features such as a ``HelpMessage`` object so permitted users can get usage information per command.

If the desire is to write manual ``HelpMessage`` handling, the ``AutoHandle bool`` can be set to false.

## HelpMessage object

This got a recent update for API 0.3 and future versions. Now with a general *--help* command in chat, a list of plugins, their commands, plus command help text can be accessed basically the same way. The ``HelpMessage`` object in ``Command`` creation provides function for custom per-command text.

### Example (in principle)
This is a type of style the ``HelpMessage`` object outputs information when using queries in-chat (when bot is running with a set of plugins).

> input: --help
> 
> output: @[username] list of plugins: [plugin.name]
>
> input: --help [plugin.name] 
>
> etc.
