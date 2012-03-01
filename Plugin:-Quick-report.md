This plugin can be useful to Recent Changes patrollers, and adds a quick report to a properly-initialized table in the page specified in the plugin's configuration (by default `User:USERNAME/RC_Patrol` where `USERNAME` is your user name). The input field next to the button can be used to accompany the report with a note.

The table must be initialized in the target page with 4 fields, for example:

```
{| class="wikitable sortable" border=1
!Diff
!Timestamp
!Type
!Notes
|}
```

See https://wiki.archlinux.org/index.php/User:Kynikos/RC_Patrol for an example.

See [the source code](https://github.com/kynikos/wiki-monkey/blob/master/src/plugins/ArchWikiQuickReport.js) for more information.