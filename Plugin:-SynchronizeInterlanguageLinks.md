This plugin synchronizes the interlanguage links of an article with those of
the pages linked by its current interlanguage links, and is found both in
editor pages and in the bot interface.

## Configuration

You need to pass a 4-element array as the third item in the [[configuration]]
array:

1. the first element is the language tag of the page where the plugin is used;
   if passing "ArchWiki", the plugin will detect the language tag
   automatically.
2. the second element is an array with a white-list of the language tags whose
   interlanguage links will be actually checked for validity and recursively
   followed to retrieve more links; if passing "ArchWiki" as a string instead,
   ArchWiki's default white list will be used.
3. the third element is an array with a list of the language tags that will be
   actually interpreted as interlanguage links; all the others, if present,
   will be ignored; if passing "ArchWiki" as a string instead, ArchWiki's
   default list will be used.
4. the fourth element is only used by the bot as the edit summary to associate
   when saving the page.
