This page explains how to develop plugins for Wiki Monkey.

**WORK IN PROGRESS**

`PluginTemplate1.js`

```
var PluginTemplate1 = new function () {
    this.main = function () {
       // put your code here
    };
};
```

`PluginExample1.js`

```
var PluginExample1 = new function () {
    this.main = function () {
        alert("Hello World");
    };
};
```


`PluginTemplate2.js`

```
var PluginTemplate2 = new function () {
    this.main = function (arg) {
       // put your code here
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


`PluginTemplate3.js`

```
var PluginTemplate3 = new function (args) {
    this.makeUI = function () {
        // create and return a DOM element
    };

    this.main = function (args) {
       // put your code here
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


`PluginTemplate4.js`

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