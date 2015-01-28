This [ArchWiki](https://wiki.archlinux.org/)-specific plugin converts direct
AUR-1.x package links to instances of Template:AUR (or Template:Pkg if the
package has been moved to the official repositories); it is found both in
editor pages and in the bot interface.

## Configuration

When used in the editor, this plugin cannot be customised, so you will have to
pass a `null` value as the third item in the [[configuration]] array.

When used in the bot, you must pass a string that will be used as the edit
summary when saving a page.
