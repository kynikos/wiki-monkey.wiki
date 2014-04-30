This plugin is specific to <https://wiki.archlinux.org/>.

This plugin filters the articles in the Recent Changes and New Pages pages. Currently its only functionality is grouping the list entries by the language of the respective article.

**Note:** this plugin is designed to work on top of MediaWiki's Recent Changes filter, which can be enabled in the user preferences.

## [[Custom configuration]]

The third argument in the configuration array is an object literal whose keys/values are parameters used by the filter:
 * *language*: the language that will be considered as default and left out of any grouping, appearing at the top of the list for every day