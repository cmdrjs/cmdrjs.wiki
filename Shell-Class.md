### Constructor

The `Shell` class creates a shell interface inside a provided HTML element.

#### Parameters
_containerNode_<br>
&nbsp;&nbsp;Type: HTMLElement<br>
&nbsp;&nbsp;The shell will be created inside this element.

_options_ (optional)<br>
&nbsp;&nbsp;Type: object<br>
&nbsp;&nbsp;An object containing optional settings.

#### Examples
```javascript
var containerElement = document.getElementById('container');
var shell = new cmdr.Shell(containerElement);
```
```javascript
var containerElement = document.getElementById('container');
var options = { 
    echo: false
};
var shell = new cmdr.Shell(containerElement, options);
```

### Options

The `Shell` class has the following options.

|Option|Description|Default|
|---|---|---|
|autoInit|Specifies whether to initialize the shell at construction.|true|
|echo|Specifies whether to capture executed commands in the shell output.|true|
|predefinedCommands|Specifies whether to initialize the shell with basic predefined commands (e.g. `help`, `cls`, `echo`).|true|
|abbreviatedCommands|Specifies whether to allow for abbreviated command names.|true|
|defaultPromptPrefix|The default prompt prefix text.|'>'|
|template|The shell HTML template. If you choose to modify the template, ensure that you have accounted for the proper elements and CSS classes such that the code can still find the proper element.|*see source code*|

### Properties

The `Shell` class has the following properties.

|Property|Description|
|---|---|
|isInitialized|Gets a value indicating whether the shell is initialized.|
|options|Gets the shell options.|
|definitions|Gets the map of command definitions for the shell.|
|promptPrefix|Gets or sets the prompt prefix text.|
|historyProvider|Gets or sets the history provider.|
|autoCompleteProvider|Gets or sets the autocomplete provider.|

### Methods

The `Shell` class has the following methods.

|Method|Description|Arguments|
|---|---|---|
|init|Initalizes the shell.||
|dispose|Disposes the shell.||
|reset|Disposes and reinitializes the shell.||
|read|Used to collect user input on keypress and optionally capture it such that it does not write to the prompt. Only usable during command execution.|*callback*: A function that is called when a character is input and is passed the character. Return `true` to continue reading characters.<br>*capture*: A value specifying whether to capture the input without writing it to the prompt.|
|readLine|Used to collect user input on enter keypress. Only usable during command execution.|*callback*: A function that is called when the enter key is pressed and is passed the line of input.|
|write|Writes a value to the shell output.|*value*: The string value to write.<br>*cssClass*: Optional. The CSS class to apply to the value (e.g. `error`, `warning`, `success`). |
|writeLine|Writes a value to the shell output and starts a new line.|*value*: The string value to write.<br>*cssClass*: Optional. The CSS class to apply to the value (e.g. `error`, `warning`, `success`). |
|writePad|Writes a value to the shell output with padding.|*value*: The string value to write.<br>*padding*: The string to use as padding.<br>*length*: The number of times to apply the padding string. Negative values will pad from the left.<br>*cssClass*: Optional. The CSS class to apply to the value (e.g. `error`, `warning`, `success`). |
|clear|Clears the shell output.||
|focus|Places user focus in the prompt.||
|blur|Removes user focus from the prompt.||
|execute|Executes a command.|*command*: The string command to execute.|
|define|Defines commands.|*name(s)*: The string name or array of string names of the command.<br>*callback*: The function that is called when the command is executed and is passed the command arguments.<br>*options*: Optional. Command options.|
|predefine|Predefines a set of basic commands.| |