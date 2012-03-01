**WARNING: THIS INFORMATION IS OUT OF DATE AND A WORK IN PROGRESS!**

1. Open Firefox's *Add-ons manager &rarr; User Scripts*.
1. Click on Wiki Monkey's *Edit* button (if it is the first time you are doing this it will ask you to choose a text editor).
1. Add the plugin with a `@require` tag in the header of the main script, as shown in the example below; for local files use the `file` protocol, for remote files use `https`.
1. Add the plugin to `WM.main()`, which requires two arguments: the first one is used for editor pages, the second one is used for diff pages. Each of these arguments is a 3-dimensional array with the following structure:
 * Level 1: this level separates the various rows of buttons that will be created.
 * Level 2: this level separates the various functions in a row. When using the shortcut buttons, the modules in each row are executed in the order they are added here.
 * Level 3: this level is where the module is actually installed: its first element is the module namespace, as a string; the second element is the label displayed on the button; the third element is passed as the argument for the module's `main` and `makeUI` methods.
1. Save and exit the editor.
1. The newly-added plugin will work at the next page reload.

`WikiMonkey.user.js`

```
// ==UserScript==

...

// @require file:///home/user/path/to/ModuleExample1.js
// ==/UserScript==

WM.main(
    [
        [
            ["ModuleExample1", "Button example 1", null]
        ]
    ],
    [
        []
    ]
);
```


`WikiMonkey.user.js`

```
// ==UserScript==

...

// @require file:///home/user/path/to/ModuleExample2.js
// ==/UserScript==

WM.main(
    [
        [
            ["ModuleExample2", "Button example 2", "Hello World"]
        ]
    ],
    [
        []
    ]
);
```


`WikiMonkey.user.js`

```
// ==UserScript==

...

// @require file:///home/user/path/to/ModuleExample3.js
// ==/UserScript==

WM.main(
    [
        [
            ["ModuleExample3", "Button example 3", ["ExampleID", "Hello World"]]
        ]
    ],
    [
        []
    ]
);
```


`WikiMonkey.user.js`

```
// ==UserScript==

...

// @require file:///home/user/path/to/ModuleExample5.js
// @require file:///home/user/path/to/ModuleExample6.js
// @require file:///home/user/path/to/ModuleExample7.js
// @require file:///home/user/path/to/ModuleExample8.js
// ==/UserScript==

WM.main(
    [
        [
            ["ModuleExample5", "Button example 5", ["ExampleID5", "Hello World 5"]],
            ["ModuleExample6", "Button example 6", ["ExampleID6", "Hello World 6"]]
        ],
        [
            ["ModuleExample7", "Button example 7", ["ExampleID7", "Hello World 7"]],
            ["ModuleExample8", "Button example 8", ["ExampleID8", "Hello World 8"]]
        ]
    ],
    [
        [
            ["ModuleExample9", "Button example 9", ["ExampleID9", "Hello World 9"]],
            ["ModuleExample10", "Button example 10", ["ExampleID10", "Hello World 10"]]
        ],
        [
            ["ModuleExample11", "Button example 11", ["ExampleID11", "Hello World 11"]],
            ["ModuleExample12", "Button example 12", ["ExampleID12", "Hello World 12"]]
        ]
    ]
);
```
