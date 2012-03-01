This plugin recurses the category tree under a given root category, then writes a Table of Contents in a specific page defined in the plugin's configuration, between two HTML comment marks:

`<!--START AUTO TOC - DO NOT REMOVE OR MODIFY THIS MARK-->` and `<!--END AUTO TOC - DO NOT REMOVE OR MODIFY THIS MARK-->`.

You cannot update a Table of Contents whose most recent revision is less than 24 hours for normal users and 60 seconds for authorized bots.

## Interface

You can choose the Table of Contents you want to update from the select menu.

## [[Custom configuration]]

You need to pass a 2-element array as the third argument in the configuration array:

1. the first element is an object literal whose keys are the names of various Table of Contents pages and whose values are 2-element arrays:
 1. the first sub-element is the title of the associated root category
 2. the second sub-element is the tag of the language to be used in the messages in the table (for example the "also in" variants): currently only "en", "fr" and "it" are available
2. the second element is the edit summary that will be submitted when saving the page