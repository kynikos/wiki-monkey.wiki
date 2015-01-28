This [ArchWiki](https://wiki.archlinux.org/)-specific plugin filters the
articles in the Recent Changes page.
Currently its only functionality is grouping the list entries by the language
of the respective article.

**Note:** this plugin is designed to work on top of MediaWiki's Recent Changes
filter, which can be enabled in the user preferences.

## Configuration

The third item in the [[configuration]] array is an object literal whose
keys/values are parameters used by the filter:
* *language*: the language that will be considered as default and left out of
  any grouping, appearing at the top of the list for each day
