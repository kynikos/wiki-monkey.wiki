Perform a global regular expression substitution, based on JavaScript's string replace method.

This plugin is used both by the bot and in editor pages.

## Interface

* *RegExp pattern*: the pattern of the regular expression, without the opening and closing `/`
* *i*: this is the ignore case flag
* *New string*: this is the second argument of JavaScript's string replace method
* *Summary*: used only by the bot, this is the edit summary that will be used when submitting the modified article

## [[Custom configuration]]

You can install more instances of this plugin in the same page, and the third argument in the configuration array lets you define a specific id for each instance: the format is a single-element array, with a string as a value representing the unique id.