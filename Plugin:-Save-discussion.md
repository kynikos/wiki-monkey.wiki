This plugin adds a quick link to the current diff in a properly-initialized table in the page specified in the plugin's configuration (by default `User:USERNAME/Discussions` where `USERNAME` is your user name).

The table must be initialized in the target page with 2 fields, for example:

```
{| class="wikitable sortable" border=1
!Reply
!Timestamp
|}
```

## [[Custom configuration]]

You need to pass a 2-element array as the third argument in the configuration array:

1. the first element is the name of the article where there is the discussions table
2. the second element is the edit summary that will be submitted when saving the page
