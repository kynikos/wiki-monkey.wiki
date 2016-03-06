This plugin recurses the category tree under a given root category, then writes
a Table of Contents in a specific page defined in the plugin's configuration,
between two HTML comment marks:

`<!--START AUTO TOC - DO NOT REMOVE OR MODIFY THIS MARK-->` and
`<!--END AUTO TOC - DO NOT REMOVE OR MODIFY THIS MARK-->`.

You cannot update a Table of Contents whose most recent revision is less than
24 hours for normal users and 60 seconds for authorized bots.

## Interface

You can choose the Table of Contents you want to update from the select menu.

## Configuration

You need to pass a 3-element array as the third argument in the
[[configuration]] array:

1. the first element can be:
   * either an object literal whose items are:
     * *root*: the title of the associated root category
     * *alsoIn*: the translation of "also in" for the language
     * *indentType*: the character to be used for indenting the entries; usually
       one of "*", "#" or ":"
     * *replace*: an array for replacing the alternative text of category links;
       its values are the pattern of the regular expression, the flags of the
       regular expression and the new string
     * *keepAltName*: boolean, if there is already a link to a particular
       category, preserve its alternative name
     * *showIndices*: boolean, use hardcoded indices and sub-indices
     * *rightToLeft*: boolean, adapt for right-to-left scripts
   * or a 2-item array whose items are:
     1. the name of a database of category tree pages; the only currently
       built-in database name is "ArchWiki"
     2. the language tag for the category tree to update
2. the second element is the edit summary that will be submitted when saving
   the page
3. the third element is a boolean value that defines whether the "also in"
   links are shown for the root category
