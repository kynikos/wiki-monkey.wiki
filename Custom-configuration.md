**Note**: this guide is written for Firefox/Scriptish configurations. Users of Firefox/Greasemonkey and Chromium/Tampermonkey should be able to adapt the instructions very easily, while users of Chromium-native, Opera and standalone versions will see that their "configuration" files actually contain also the entire code of Wiki Monkey, since these platforms don't support requiring and caching external files. They will need to ignore instructions about changes to the header tags, and instead add the code of possible custom plugins directly into the file; the configuration functions described below in this document are located at the bottom of those configuration files.

There are two methods for creating a custom configuration script:

1. **Editing the currently-installed configuration:** open the currently-installed configuration file, for example in Firefox go to *Add-ons manager &rarr; User Scripts*, then click on Wiki Monkey's *Edit* button (if it is the first time you are doing this it will ask you to choose a text editor): you will be shown the currently-installed configuration file. After following the *Configuration structure* section save the file and the custom configuration will be available at the next page reload.
2. **Creating a new configuration script:** just save one of the [[default configuration scripts|Getting started#Installation]] on your pc and open it in a text editor. After following the *Configuration structure* section save the file and install it as a new Scriptish script; you can even upload it to a server and install it like the default configurations.

## Configuration structure

Wiki Monkey's configuration files are actually Scriptish's scripts, so they must start with the standard Scriptish header, whose meta keys are described in <https://github.com/scriptish/scriptish/wiki/Manual:-Metadata-Block>.

If you are going to add any custom plugins, you will have to add them with `@require` tags; for local files use the `file` protocol, for remote files use `https`.

Once you are done with the header, you have to edit the JavaScript part below: as you can see it is made of a series of calls to some functions in the `WM.UI` module, that configure the user interface, and finally there is the call to `WM.main()` which actually starts Wiki Monkey. You just have to modify the argument of one or more `WM.UI` functions: these can be distinguished in groups according to the format required by their argument. If you provide no argument at all, the related part of Wiki Monkey will be disabled.

### Formats

#### "Grid" format

* `WM.UI.setEditor(arg)`: defines the plugins that will be installed in editor pages.
* `WM.UI.setDiff(arg)`: defines the plugins that will be installed in diff pages.
* `WM.UI.setSpecial(arg)`: defines the plugins that will be installed in *Special:SpecialPages*.

`arg` is an array that defines how the plugins will be displayed in the "button grid" of Wiki Monkey's interface: each element of this array is another array that defines a "row" in the grid.

Each "row" array contains a series of arrays, each of which defines the configuration of a specific plugin.

Each "configuration" array is structured as defined further below in the page.

#### "Bot" format

* `WM.UI.setCategory(arg)`: defines the plugins that will be installed in *Category* pages.
* `WM.UI.setWhatLinksHere(arg)`: defines the plugins that will be installed in *Special:WhatLinksHere* pages.
* `WM.UI.setLinkSearch(arg)`: defines the plugins that will be installed in *Special:LinkSearch*.
* `WM.UI.setSpecialList(arg)`; defines the plugins that will be installed in list pages under *Special:SpecialPages*.

`arg` is an array that defines the plugins that will be available in Wiki Monkey's bot interface: each element of this array is another array that defines the configuration of a specific plugin.

Each "configuration" array is structured as defined further below in the page.

#### "Filter" format

* `WM.UI.setRecentChanges(arg)`; defines the plugins that will be installed in *Special:RecentChanges*.

`arg` is an array that defines the plugins that will be available in the Recent Changes filter: each element of this array is another array that defines the configuration of a specific plugin.

Each "configuration" array is structured as defined in the next section.

### Configuration arrays

The first element of a configuration array is the plugin name; the second element is the label that will be displayed on the button in a "grid" interface or on the plugin selector in a "bot" interface; the third element is passed as the argument for the plugin's main methods.

* See [[Bundled plugins]] for descriptions of each plugin's required arguments to be passed as the third element of the configuration array.
* See [[Plugin development]] for more information about the plugin's main methods.
