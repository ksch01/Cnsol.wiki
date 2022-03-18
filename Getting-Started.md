# Getting Started

This section will show how to quickly get started with the library by walking through the implementation of a virtual console which is able to run a few commands from the command line.

For this porpuse the following steps will be walked through and explained.

1. [Create a virtual console](#create_a_virtual_console)
2. [Create and add commands](#create_and_add_commands)
3. [Prompt the command line for input](#prompt_the_command_line_for_input)

## 1. Create a virtual console <a name="create_a_virtual_console"></a>

In order to create the programm first of all a virtual console has to be created. 

Virtual consoles are resambled by instances of the `Cnsol` class. An instance can be obtained by calling the constructor of the `Cnsol` class. The constructor takes in one parameter which is a `CommandParser`. For now we will use a predefined parser that parses a string to a command with parameters.

	Cnsol<String> myCnsol = new Cnsol<>(StringCommandParser.instance);

 We'll later invoke the `Cnsol.run` method of this instance to run any added commands.

The type parameter resembles the type of the input later passed to the run method. This input will be used to identify a command and the parameters the command will be executed with. Since we want to run commands from the command line `String` will perfectly fit for the type parameter in this case.

Keep in mind that the defined `CommandParser` has to be of the same type as the `Cnsol` instance that will be created.

## 2. Create and add commands<a name="create_and_add_commands"></a>

The next step is to create and add commands to our virtual console.

Commands are resambled by instances of the `Command` class. Once again instances can be obtained by calling the constructor. The constructor takes in two parameters this time.

* String name: The name of the command. Command names of commands from the same virtual console have to be unique in order to be able to indentify each of the commands by its name. Case does not matter.
* Consumer\<Parameters> execution: The code that will be executed when the command is executed by the virtual console. This code will be invoked with a Parameters instance as parameter. From this instance the parameters the command was executed with can be queried.

First for simplicities sake we declare a command which will exit the programm. We will call this command "exit" and upon execution make it set a boolean variable called running to false. The constructor call will look the following:

	Command exitCommand = new Command("exit", (parameters) -> {
		running.set(false);
	});

Since we use a lambda expression to declare the command execution we have to use an 'AtomicBoolean' rather than a primitive one. The full declaration including the above contructor call will look the following:

	AtomicBoolean running = new AtomicBoolean(true);
	Command exitCommand = new Command("exit", (parameters) -> {
		running.set(false);
	};

Every command has to be added to the virtual console before it actually can be executed. This is achived by simply calling the `Cnsol.add` method of the according `Cnsol` instance with the command as parameter.

	myCnsol.add(exitCommand);

This command is now ready to be executed by the virtual console but it obviously makes no use of any parameters supplied. In fact it just ignores any parameter that might be passed when executing this command. If you don't care about parameters just skip to the [next section](#prompt_the_command_line_for_input). 

We will now declare a second command. This command will be called "add" and will add the first two integer parameters together and print the result to the console. The constructor call looks pretty similar to the above one except the execution because for this command we have to use parameters which can be quite complex. The constructor call for this command will look as follows:

	Command addCommand = new Command("add", (parameters) -> {
	
		//Query the parameters with name "0" and "1"
		//The names are specified by the CommandParser we have declared in the Cnsol constructor call
		
		Parameter<Integer> a = parameters.get("0");
		Parameter<Integer> b = parameters.get("1");
		
		//Check weather both parameters are valid integer values
		//If not print an error message for our user
		//Else add the values together and print the result
		
		if(!a.isValid() || !b.isValid()){
			System.out.println("First and second parameter have to be valid Integer values!");
		}else{
			System.out.println("Result: " + (a.value() + b.value()));
		}
	});

This command will now get the first two parameters supplied and check if they are valid. If so they will be added and the result will be printed to the console. Else an error message is printed instead.

The names of the parameter are defined "0" for the first parameter and "1" for the second parameter by the `CommandParser` that is used by our virtual console. The `StringCommandParser` we have used takes in a string, devides this string into words seperated by spaces, uses the first word as command name, and each following as parameter with the position of this parameter as name.

Don't forget to add the command to our virtual console!

	myCnsol.add(addCommand);

## 3. Prompt the command line for Input<a name="prompt_the_command_line_for_input"></a>

Now that we have declare a virtual console and all our commands we only have to get the input from the user and let it be ran by out virtual console. In this example we will use a `Scanner` to get the input and infinitly loop the run method with the next line supplied by the scanner. To make out exit command work we have to do one more thing: use our running variable for the while loop. The code is pretty straight forward and looks the following:

	Scanner scanner = new Scanner(System.in);
	while(running.get()){
		myCnsol.run(scanner.nextLine());
	}

Now if we run the programm we can run our prior defined commands by simply typing the command name into the console. For our second command we also have to put in the first two parameters as integer in order not to get an error message.

## Congratulations!

You have funished the quick start guide. In order to get more information take a look at the detailed element documentations. The links can be found on the [home page](https://github.com/ksch01/Cnsol/wiki) of this wiki.