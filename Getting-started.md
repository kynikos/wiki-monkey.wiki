## Preparation

### Firefox
Make sure you have installed **either** the [Scriptish](https://addons.mozilla.org/en-US/firefox/addon/scriptish/) add-on (recommended) **or** the [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) add-on.

### Chromium
Make sure you have installed the [Tampermonkey](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo) extension. Even though Chromium has native support for user scripts, this has [some limitations](http://www.chromium.org/developers/design-documents/user-scripts), and Tampermonkey is necessary in order to support Wiki Monkey's features.

## Installation
Now just click on the link of **one** of the following Wiki Monkey configurations and your browser should ask you to install it:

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

**Note**: Chromium will first ask you whether you want to install the script with the native support or through Tampermonkey: of course you need to choose the Tampermonkey option.

## Updates

### Scriptish (Firefox)
Open Firefox's *Add-ons Manager* (*Tools -> Add-ons*), select *User Scripts*, right-click on Wiki Monkey and choose *Find Updates*.

If you want to enable **automatic updates**, choose *Show More Information* instead, then set *Automatic Updates* to *On*.

Scriptish's perferences are available in Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting the *Extensions* tab.

### Greasemonkey (Firefox)
**Note**: Experimental feature: please check periodically for new releases, and in case Wiki Monkey is not updated please report a bug [here](https://github.com/kynikos/wiki-monkey/issues).

Greasemonkey should enable automatic updates by default, you can check opening Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting *User Scripts*, right-clicking on *Wiki Monkey* and verifying *Automatic check for updates* is ticked.

Greasemonkey's perferences are available in Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting the *Extensions* tab.

### Tampermonkey (Chromium)
**Note**: Experimental feature: please check periodically for new releases, and in case Wiki Monkey is not updated please report a bug [here](https://github.com/kynikos/wiki-monkey/issues).

Tampermonkey should enable automatic updates by default, you can check opening *Tools -> Extensions*, selecting Tampermonkey's options, selecting the *Settings* tab and verifying the settings for *Check Interval* in the *Script Update* section.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be accessed within some particular pages in the wiki.

See [[Bundled plugins]] for more information.