This page explains how to develop plugins for Wiki Monkey.

**WARNING: THIS INFORMATION IS OUT OF DATE AND A WORK IN PROGRESS!**

`ModuleTemplate1.js`

```
var ModuleTemplate1 = new function () {
    this.main = function () {
       // put your code here
    };
};
```

`ModuleExample1.js`

```
var ModuleExample1 = new function () {
    this.main = function () {
        alert("Hello World");
    };
};
```


`ModuleTemplate2.js`

```
var ModuleTemplate2 = new function () {
    this.main = function (arg) {
       // put your code here
    };
};
```

`ModuleExample2.js`

```
var ModuleExample2 = new function () {
    this.main = function (arg) {
        alert(arg);
    };
};
```


`ModuleTemplate3.js`

```
var ModuleTemplate3 = new function (args) {
    this.makeUI = function () {
        // create and return a DOM element
    };

    this.main = function (args) {
       // put your code here
    };
};
```

`ModuleExample3.js`

```
var ModuleExample3 = new function () {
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


`ModuleTemplate4.js`

```
var ModuleTemplate4 = new function () {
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