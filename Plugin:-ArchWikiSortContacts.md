This [ArchWiki](https://wiki.archlinux.org/)-specific plugin sorts the entries
of specifically-formatted user lists.

The plugin is disabled by default.

## Configuration options and default values

* `enabled`: `false`
* `special_menu`: `["Sort staff contacts"]`
* `edit_summary`: `"automatically sort list according to recent activity"`
  The edit summary that will be submitted when saving the page.
* `pages`: `[` see below `]`

### Pages

An array of objects.

ArchWiki:Administrators:
* `title`: `"ArchWiki:Administrators"`
  The name of the article where there is the user list.
* `recent_days`: `30`
  The number of days to consider when counting the users' edits.
* `inactive_limit`: `30`
  The minimum number of edits that have to have been done
  in the chosen period for a user to be considered active.
* `inactive_message`: `"The following Administrators are currently
  einactive (less than 30 edits in the last 30 days):"`
  The string that introduces inactive users.

ArchWiki:Maintainers:
* `title`: `"ArchWiki:Maintainers"`
* `recent_days`: `30`
* `inactive_limit`: `10`
* `inactive_message`: `"The following Maintainers are currently
  inactive (less than 10 edits in the last 30 days):"`
