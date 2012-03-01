This plugin can be useful to Recent Changes patrollers, and adds a quick report to a properly-initialized table in the page specified in the plugin's configuration (by default `User:USERNAME/RC_Patrol` where `USERNAME` is your user name).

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

## [[Custom configuration]]

You need to pass a 3-element array as the third argument in the configuration array:

1. the first element is a unique id (string) that you should use in case you want to install more than one instance of this plugin in the same interface
2. the second element is the name of the article where there is the reports table
3. the third element is the edit summary that will be submitted when saving the page