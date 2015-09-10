This [ArchWiki](https://wiki.archlinux.org/)-specific plugin can be useful to
Recent Changes patrols, and adds a quick report to a properly-initialized table
in the page specified in the plugin's configuration (by default
`ArchWiki:Reports`).

The table must be initialized in the target page with 4 fields, for example:

```
{| class="wikitable sortable" border=1
!Diff
!Timestamp
!Type
!Notes
|}
```

## Interface

The select menu lets you choose the report type (*content* or *style*).

The input field can be used to accompany the report with a note.

## Configuration

You need to pass a 2-element array as the third item in the [[configuration]]
array:

1. The first element is the name of the article where there is the reports
   table.
2. The second element is the edit summary that will be submitted when saving
   the page. `%` is treated as a special character; `%t` is substituted with
   the reported article's title.
