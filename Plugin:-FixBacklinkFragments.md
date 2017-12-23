Bot plugin that checks and tries to fix any broken links to specific sections
of a target article which can be specified through a text field.
In `Special:WhatLinksHere` pages the target defaults to the linked page.

This plugin also supports `Template:Related` and `Template:Related2` in the
[ArchWiki](https://wiki.archlinux.org/).

## Configuration options and default values

* `enabled`: `true`
* `option_label`: `"Fix links to specific sections of a target page"`
* `edit_summary`: `"fix links to specific sections"`
  The string that will be used as the edit summary when saving a page.
