This [ArchWiki](https://wiki.archlinux.org/)-specific plugin tries to recognize
and reorder the elements in the header of the article, as defined in
[ArchWiki - Help:Style](https://wiki.archlinux.org/index.php/Help:Style):

* MediaWiki magic words
* categories
* interlanguage links

It also displays warnings for mistakes that cannot be fixed automatically.

## Configuration

This plugin cannot be customised, so you will have to set a `null` value as the
third item in the [[configuration]] array.
