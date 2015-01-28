This [ArchWiki](https://wiki.archlinux.org/)-specific plugin filters the
articles in the New Pages page. Currently its only functionality is grouping
the list entries by the language of the respective article.

## Configuration

The third item in the [[configuration]] array is an object literal whose
keys/values are parameters used by the filter:
* *language*: the language that will be considered as default and left out of
  any grouping, appearing at the top of the list
