This plugin is specific to <https://wiki.archlinux.org/>.

This plugin tries to recognize and reorder the elements in the header of the article, as defined in <https://wiki.archlinux.org/index.php/Help:Style>:

* MediaWiki magic words
* categories
* `Template:i18n`
* interlanguage links

It also displays warnings for mistakes that cannot be fixed automatically, and adds `Template:i18n` if it is not present.

## [[Custom configuration]]

This plugin cannot be customised, so you will have to pass a `null` value to the third argument in the configuration array.