Synchronize the interlanguage links of an article with those of the pages linked by the current interlanguage links. 

**Note**: if configured to use interlanguage links that point to external domains (see "Custom configuration" below), thus requiring cross-origin requests, this plugin will work only with the Greasemonkey/Tampermonkey/Violentmonkey configurations.

This plugin is used both by the bot and in editor pages.

## [[Custom configuration]]

You need to pass a 3-element array as the third argument in the configuration array:

1. the first element is a function that takes the title as an input and must return the language tag associated to it;
2. the second element is an array with a list of the language tags that will be actually interpreted as interlanguage links; all the others, if present, will be ignored.
3. the third element is an array with a white-list of the language tags whose interlanguage links will be actually checked for validity and recursively followed to retrieve more links.