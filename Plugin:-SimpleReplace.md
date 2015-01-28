This plugin performs a global regular expression substitution and is found
both in editor pages and in the bot interface.

## Interface

* *RegExp pattern*: a
  [JavaScript regular expression](https://developer.mozilla.org/en/docs/Web/JavaScript/Guide/Regular_Expressions),
  without the opening and closing `/`
* *i*: the ignore case flag
* *New string*: the string to be substituted to the the matches of the regular
  expression; capturing groups can be referenced as described in
  [JavaScript's String replace reference]([JavaScript's String replace method](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replace)
* *Summary*: used only by the bot, this is the edit summary that will be
  submitted when saving the modified article

## Configuration

This plugin cannot be customised, so you will have to set a `null` value as the
third item in the [[configuration]] array.
