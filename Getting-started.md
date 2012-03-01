## Installation

Make sure you have installed [Scriptish](https://addons.mozilla.org/en-US/firefox/addon/scriptish/) for Mozilla Firefox.

**Note:** *Google Chrome/Chromium users can try [Tampermonkey](http://code.google.com/p/tampermonkey/), but Wiki Monkey is not tested against it and does not currently support it.*

Now just click on the link of one of the following Wiki Monkey configurations and Firefox should ask you to install it:

* [Editor](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-editor.user.js): provides only manual-editing aid functions in editor pages
* [Patrol](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-patrol.user.js): Editor + quick-report functions in diff pages
* [Bot](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-bot.user.js): Patrol + automatic operations on list pages (currently only *Special:WhatLinksHere* pages)
* [Dev-Editor](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-editor.user.js): latest Editor development release (unstable)
* [Dev-Patrol](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-patrol.user.js): latest Patrol development release (unstable)
* [Dev-Bot](https://raw.github.com/kynikos/wiki-monkey/development/src/configurations/WikiMonkey-bot.user.js): latest Bot development release (unstable)

Otherwise [[create your own configuration|Custom configuration]].

**Warning: although it is possible to keep multiple configurations of Wiki Monkey installed together, make sure to enable only one at a time.**

## Updates

Open Firefox's *Add-ons Manager* (*Tools -> Add-ons*), select *User Scripts*, right-click on Wiki Monkey and choose *Find Updates*.

If you want to enable **automatic updates**, choose *Show More Information* instead, then set *Automatic Updates* to *On*.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be accessed within some particular pages in the wiki.

See [[Bundled plugins]] for more information.