## Installation

**Note:** if updating from a **2.x** or **1.x** version, you might have to
manually uninstall the previous version.

### With a browser user-script extension (recommended)

Start by installing a user-script engine for your browser:

* **Greasemonkey**: [Firefox](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/)
* **Tampermonkey**:
  [Chrome/Chromium](https://tampermonkey.net/?ext=dhdg&browser=chrome),
  [Edge](https://tampermonkey.net/?ext=dhdg&browser=edge),
  [Safari](https://tampermonkey.net/?ext=dhdg&browser=safari),
  [Firefox](https://tampermonkey.net/?ext=dhdg&browser=firefox),
  [Opera Next](https://tampermonkey.net/?ext=dhdg&browser=opera)
* **Violentmonkey**:
  [Opera](https://addons.opera.com/en/extensions/details/violent-monkey),
  [Chrome/Chromium](https://chrome.google.com/webstore/detail/violent-monkey/jinjaccalgkegednnccohejagnlnfdag)

Now just click on the following links for the wikis where you want to use Wiki
Monkey, and your browser should ask you to install it:

* **ArchWiki**: [install](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-ArchWiki.user.js)
* **Wikipedia**: [install](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-Wikipedia.user.js)

Greasemonkey, Tampermonkey and Violentmonkey should all be able to update Wiki
Monkey automatically, but you can double-check that automatic updates are
enabled in the respective extensions' interfaces.

### As a wiki user script

**Note:** with this method the plugins that make cross-domain requests will not
be available.

ArchWiki and Wikipedia support
[user scripts](https://www.mediawiki.org/wiki/Manual:Interface/JavaScript),
just add one of the following lines to your **User:Name/common.js** page.

For **ArchWiki**:

    mw.loader.load('https://raw.githubusercontent.com/kynikos/wiki-monkey/master/dist/WikiMonkey-ArchWiki-mw.user.js');

For **Wikipedia**:

    mw.loader.load('https://raw.githubusercontent.com/kynikos/wiki-monkey/master/dist/WikiMonkey-Wikipedia-mw.user.js');

**Note:** this may not work on all browsers, see
[[Troubleshooting#browser-complains-about-mime-content-type-mismatch]] for a
possible problem and its workaround.

### As a standalone script

**Note:** with this method the plugins that make cross-domain requests will not
be available.

If your browser only supports raw JavaScript files, try to use the following
standalone versions. Wiki Monkey requires jQuery, so the following versions
are bundled with it:

* **ArchWiki**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-ArchWiki-sa.user.js)
* **Wikipedia**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-Wikipedia-sa.user.js)

The following versions instead do not contain jQuery, so they can be useful if
you are including jQuery by some other means:

* **ArchWiki**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-ArchWiki-sa-lite.user.js)
* **Wikipedia**: [install/download](https://raw.github.com/kynikos/wiki-monkey/master/dist/WikiMonkey-Wikipedia-sa-lite.user.js)

When installed as a standalone script, Wiki Monkey will not be updated
automatically, so you will have to manually check for updates periodically, or
watch this GitHub's project.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be
accessed from within some particular pages in the wiki. Also some modifications
to MediaWiki's interface are installed.

See [[Usage]] and [[Bundled plugins]] for more information.

## Configuration

See [[Configuration]] for instructions.
