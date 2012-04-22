## Installation

Make sure you have installed [Scriptish](https://addons.mozilla.org/en-US/firefox/addon/scriptish/) for Mozilla Firefox.

**Note:** *Google Chrome/Chromium users can try [Tampermonkey](http://code.google.com/p/tampermonkey/), but Wiki Monkey is not tested against it and does not currently support it.*

Now just click on the link of one of the following Wiki Monkey configurations and Firefox should ask you to install it:

* [Editor](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-editor.user.js): provides only manual-editing aid functions in editor pages
* [Bot](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-bot.user.js): Editor + automatic operations on list pages
* [ArchWiki-Editor](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikieditor.user.js): Editor + specific tools for [wiki.archlinux.org](https://wiki.archlinux.org/)
* [ArchWiki-Patrol-Lite](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrollite.user.js): provides a quick-report function in diff pages of [wiki.archlinux.org](https://wiki.archlinux.org/)
* [ArchWiki-Patrol](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrol.user.js): ArchWiki-Editor + ArchWiki-Patrol-Lite
* [ArchWiki-Bot](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikibot.user.js): Bot + specific tools for [wiki.archlinux.org](https://wiki.archlinux.org/)
* [Dev-Editor](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-editor.user.js): latest Editor development release (unstable)
* [Dev-Bot](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-bot.user.js): latest Bot development release (unstable)
* [Dev-ArchWiki-Editor](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-archwikieditor.user.js): latest ArchWiki-Editor development release (unstable)
* [Dev-ArchWiki-Patrol-Lite](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-archwikipatrollite.user.js): latest ArchWiki-Patrol-Lite development release (unstable)
* [Dev-ArchWiki-Patrol](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-archwikipatrol.user.js): latest ArchWiki-Patrol development release (unstable)
* [Dev-ArchWiki-Bot](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-archwikibot.user.js): latest ArchWiki-Bot development release (unstable)

Otherwise [[create your own configuration|Custom configuration]].

**Warning: although it is possible to keep multiple configurations of Wiki Monkey installed together, make sure to enable only one at a time.**

## Updates

Open Firefox's *Add-ons Manager* (*Tools -> Add-ons*), select *User Scripts*, right-click on Wiki Monkey and choose *Find Updates*.

If you want to enable **automatic updates**, choose *Show More Information* instead, then set *Automatic Updates* to *On*.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be accessed within some particular pages in the wiki.

See [[Bundled plugins]] for more information.