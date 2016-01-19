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
|echo|Specifies whether to capture executed commands in the shell output.|true|
|promptPrefix|The default prompt prefix text.|'>'|
|template|The shell HTML template. If you choose to modify the template, ensure that you have accounted for the proper elements and CSS classes such that the code can still find the proper element.|*see source code*|
|theme|The shell theme.|'cmd'|
|historyProvider|The history provider.|null (default)|
|autoCompleteProvider|The autocomplete provider.|null (default)|
|definitionProvider|The definition provider.|null (default)|
|commandHandler|The command handler.|null (default)|

### Properties

The `Shell` class has the following properties.

|Property|Description|
|---|---|
|isInitialized|Gets a value indicating whether the shell is initialized.|
|options|Gets the shell options.|
|promptPrefix|Gets or sets the prompt prefix text.|
|echo|Gets or sets a value specifying whether to capture executed commands in the shell output.|
|historyProvider|Gets or sets the history provider.|
|autoCompleteProvider|Gets or sets the autocomplete provider.|
|definitionProvider|Gets or sets the definition provider.|
|commandHandler|Gets or sets the command handler.|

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
|writePad|Writes a value to the shell output with padding.|*value*: The string value to write.<br>*length*: The number of times to apply the padding string. Negative values will pad from the left.<br>*char*: The character to use as padding.<br>*cssClass*: Optional. The CSS class to apply to the value (e.g. `error`, `warning`, `success`). |
|writeTable|Writes out a table provided an array.|*data*: An array of items to display in the table.<br>*columns*: An array of columns defined as strings in the following format: "key\|padding length (* for no padding).\|header" (e.g. "name\|10\|Name")<br>*showHeaders*: A value specifying whether to show column headers.<br>*cssClass*: Optional. The CSS class to apply to the value (e.g. `error`, `warning`, `success`). |
|clear|Clears the shell output.||
|focus|Places user focus in the prompt.||
|blur|Removes user focus from the prompt.||
|on|Registers an event handler|*event*: The event name<br>*handler*: The event handler.|
|off|Unregisters an event handler|*event*: The event name<br>*handler*: The event handler.|
|execute|Executes a command.|*command*: The string command to execute.<br>*...args*: Optional. Arguments to pass to the command.|
|cancel|Requests cancellation of the current command.||