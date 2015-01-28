This is an [ArchWiki](https://wiki.archlinux.org/)-specific plugin: it checks
the existence of the packages and groups linked through Template:Pkg,
Template:AUR and Template:Grp and tries to update any broken template; it is
found both in editor pages and in the bot interface.

## Configuration

When used in the editor, this plugin cannot be customised, so you will have to
pass a `null` value as the third item in the [[configuration]] array.

When used in the bot, you must pass a string that will be used as the edit
summary when saving a page.
