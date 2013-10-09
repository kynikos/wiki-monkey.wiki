This is an ArchWiki-specific plugin: it converts direct AUR-1.x package links to instances of Template:AUR (or Template:Pkg if the package has been moved to the official repositories).

**Note**: this plugin requires cross-origin requests, hence it will work only with the Scriptish/Greasemonkey/Tampermonkey configurations.

This plugin is used both in editor pages and by the bot in Special:LinkSearch.

## [[Custom configuration]]

This plugin cannot be customised, so you will have to pass a `null` value to the third argument in the configuration array.