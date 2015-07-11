## Installation

### Firefox/Chromium/Opera

Start by installing a user script engine for your browser:

* **Firefox:** [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/)
* **Chromium:** [Tampermonkey](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo)
* **Opera:** [Violentmonkey](https://addons.opera.com/en/extensions/details/violent-monkey)

Now just click on the following links for the wikis where you want to use Wiki
Monkey, and your browser should ask you to install it:

* **ArchWiki**: [install](https://raw.github.com/kynikos/wiki-monkey/master/scripts/WikiMonkey-ArchWiki.user.js)
* **Wikipedia**: [install](https://raw.github.com/kynikos/wiki-monkey/master/scripts/WikiMonkey-Wikipedia.user.js)

Greasemonkey, Tampermonkey and Violentmonkey should all be able to update Wiki
Monkey automatically, but you can double-check that automatic updates are
enabled in the respective extensions' interfaces.

### Other browsers

It could be possible to install Wiki Monkey in other browsers in ways similar
to one of the browsers above. If your browser only supports raw JavaScript
files, try to use the following "standalone" versions of Wiki Monkey:

* **ArchWiki**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/scripts/WikiMonkey-ArchWiki-standalone.user.js)
* **Wikipedia**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/scripts/WikiMonkey-Wikipedia-standalone.user.js)

**Note** that when using the standalone version the plugins that need
cross-domain requests will not work, so they are disabled in the configuration.

When installed in this way, Wiki Monkey will hardly be updated automatically,
so you will have to manually check for updates periodically, or watch this
GitHub's project.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be
accessed from within some particular pages in the wiki. Also some modifications
to MediaWiki's interface are installed.

See [[Usage]] and [[Bundled plugins]] for more information.

## Configuration

See [[Configuration]] for instructions.
