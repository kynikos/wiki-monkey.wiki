This is an ArchWiki-specific plugin: it checks the existence of the packages and groups linked through Template:Pkg, Template:AUR and Template:Grp and tries to update any broken template.

**Note**: this plugin requires cross-origin requests, hence it will work only with the Scriptish/Greasemonkey/Tampermonkey configurations.

This plugin is used both in editor pages and by the bot in Special:WhatLinksHere pages.

## [[Custom configuration]]

When used in the editor, this plugin cannot be customised, so you will have to pass a `null` value to the third argument in the configuration array.

When used in the bot, a 1-element array must be passed, whose element is a string that will be used as the edit summary when saving a page.