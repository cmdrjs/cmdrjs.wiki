### Constructor

The `OverlayConsole` class creates a console interface that is global to the page, overlays the entire page and can be opened and closed.

The `OverlayConsole` class extends the `Console` class and therefore inherits the members and options documented [here](https://github.com/cmdrjs/cmdrjs/wiki/Console-Class).

NOTE: The `OverlayConsole` is a singleton (sort of). Upon construction, if another intance exists, that instance is disposed before the new instance is initialized.

#### Parameters
_options_ (optional)<br>
&nbsp;&nbsp;Type: object<br>
&nbsp;&nbsp;An object containing optional settings.

#### Examples
```javascript
var console = new cmdr.OverlayConsole();
```
```javascript
var options = { 
    echo: false
};
var console = new cmdr.OverlayConsole(options);
```

### Options

The `OverlayConsole` class has all of the options of the `Console` class as well as the following options.

|Option|Description|Default|
|---|---|---|
|autoOpen|Specifies whether to open the console overlay at initialization.|false|
|openKey|The key code to open the console overlay.|192 (~)|
|closeKey|The key code to close the console overlay.|27 (Esc)|

### Properties

The `OverlayConsole` class has all of the properties of the `Console` class as well as the following properties.

|Property|Description|
|---|---|
|isOpen|Gets a value indicating whether the overlay console is open.|

### Methods

The `OverlayConsole` class has all of the methods of the `Console` class as well as the following methods.

|Method|Description|Arguments|
|---|---|---|
|open|Opens the overlay console.||
|close|Closes the overlay console.||