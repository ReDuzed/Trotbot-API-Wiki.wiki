## Writing a Command

Writing commands is streamlined with the use of the ``ChatRoom.AddCommand(...)`` method. This method returns a ``Command`` object which is useful for command-specific events using ``OnCommandEvent``. The ``AddCommand(...)`` method has a few features such as a ``HelpMessage`` object so permitted users can get usage information per command.

If the desire is to write manual ``HelpMessage`` handling, the ``AutoHandle bool`` can be set to false.