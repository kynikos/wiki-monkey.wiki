This [ArchWiki](https://wiki.archlinux.org/)-specific plugin adds a row with a
link to a diff page and its timestamp in a properly-initialized table
in the page specified in the plugin's configuration.

The table must be initialized in the target page with 2 fields, for example:

```
{| class="wikitable sortable" border=1
!Reply
!Timestamp
|}
```

The plugin is disabled by default.

## Configuration options and default values

* `enabled`: `false`
* `diff_menu`: `["Save discussion"]`
* `page`: `null`
  The name of the article where there is the reports table.
* `edit_summary`: `"add discussion"`
  The edit summary that will be submitted when saving the page.
  `%` is treated as a special character; `%t` is substituted with
  the reported article's title.
