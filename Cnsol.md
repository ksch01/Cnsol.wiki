# Cnsol (Virtual Console)

A `Cnsol<T>` instance resambles a virtual console. The type `T` is the type that contains the information wich command should be executed and the parameters with wich this command should be executed with. An instance of type `T` is passed to the virtual console when trying to invoke a command.

A virtual console can be aquired by calling the constructor of the `Cnsol` class. The constructor takes one parameter.

* CommandParser\<T> commandParser: The command parser converting the initial execution information of type `T` to a string that contains the command name of the command that will be executed and a map that maps parameter names to their values. (For more information take a look at the [Execution Environment](https://www.github.com/ksch01/Cnsol/wiki/Execution%20Environment) section)

To invoke commands from this virtual console the `Cnsol.run` method of the `Cnsol` instance has to be called. This method takes in one parameter of type `T`. The parameter passed to this method contains the command name and parameters for this specific execution. The information will automatically be parsed by the command parser specified in the constructor.

Only commands that have previously been added to the virtual console are taken into account when trying to invoke a command. A command can be added to the virtual console by calling the `Cnsol.addCommand` method of the `Cnsol` instance. This method takes in one parameter which is the command that is desired to be added to this virtual console. (For more information on commands take a look at the [Commands](https://www.github.com/ksch01/Cnsol/wiki/Commands) section)