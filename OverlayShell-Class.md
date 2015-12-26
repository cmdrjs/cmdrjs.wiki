### Constructor

The `OverlayShell` class creates a shell interface that is global to the page, overlays the entire page and can be opened and closed.

The `OverlayShell` class extends the `Shell` class and therefore inherits the members and options documented [here](https://github.com/cmdrjs/cmdrjs/wiki/Shell-Class).

NOTE: The `OverlayShell` is a singleton (sort of). Upon construction, if another intance exists, that instance is disposed before the new instance is initialized.

#### Parameters
_options_ (optional)<br>
&nbsp;&nbsp;Type: object<br>
&nbsp;&nbsp;An object containing optional settings.

#### Examples
```javascript
var shell = new cmdr.OverlayShell();
```
```javascript
var options = { 
    echo: false
};
var shell = new cmdr.OverlayShell(options);
```

### Options

The `OverlayShell` class has all of the options of the `Shell` class as well as the following options.

|Option|Description|Default|
|---|---|---|
|autoOpen|Specifies whether to open the shell overlay at initialization.|false|
|openKey|The key code to open the shell overlay.|192 (~)|
|closeKey|The key code to close the shell overlay.|27 (Esc)|

### Properties

The `OverlayShell` class has all of the properties of the `Shell` class as well as the following properties.

|Property|Description|
|---|---|
|isOpen|Gets a value indicating whether the overlay shell is open.|

### Methods

The `OverlayShell` class has all of the methods of the `Shell` class as well as the following methods.

|Method|Description|Arguments|
|---|---|---|
|open|Opens the overlay shell.||
|close|Closes the overlay shell.||