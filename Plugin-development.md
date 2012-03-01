This is a tutorial explaining how to develop plugins for Wiki Monkey.

**WORK IN PROGRESS: if you want to develop a plugin just submit a bug requesting to complete this tutorial ;) I'll be pleased to help you as soon as possible!**

`PluginExample1.js`

```
var PluginExample1 = new function () {
    this.main = function () {
        alert("Hello World");
    };
};
```

`PluginExample2.js`

```
var PluginExample2 = new function () {
    this.main = function (arg) {
        alert(arg);
    };
};
```

`PluginExample3.js`

```
var PluginExample3 = new function () {
    this.makeUI = function (args) {
        id = args[0];

        input = document.createElement('input');
        input.setAttribute('type', 'text');
        input.id = id;
       
        return input;
    };

    this.main = function (args) {
        id = args[0];
        msg = args[1];

        text = document.getElementById(id).value;
        alert(msg);
    };
};
```

`PluginTemplate.js`

```
var PluginTemplate4 = new function () {
    var privateVariable = null;

    var privateFunction = function (args) {
        // put your code here
    };

    this.publicVariable = null;

    this.publicFunction = function (args) {
        // put your code here
    };
    
    this.makeUI = function (args) {
        // create and return a DOM element
    };

    this.main = function (args) {
       // put your code here
    };
};
```