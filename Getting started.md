## Installation

### Firefox

Make sure you have installed the [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) extension.

Now just click on the link of **one** of the Wiki Monkey configurations from the "Greasemonkey/Tampermonkey/Violentmonkey" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below and your browser should ask you to install it.

**Note**: Starting from version 1.16.0, Wiki Monkey does not support Scriptish anymore. The Firefox users who were using it should install Greasemonkey instead and reinstall Wiki Monkey.

### Chromium
Wiki Monkey can be installed in two ways: either using Tampermonkey or exploiting Chromium's native support for user scripts.

* **Tampermonkey (recommended)**

 Make sure you have installed the [Tampermonkey](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo) extension.

 Now just click on the link of **one** of the Wiki Monkey configurations from the "Greasemonkey/Tampermonkey/Violentmonkey" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below and your browser should ask you to install it.

* **Native support**

 Just click on the link of **one** of the Wiki Monkey configurations from the "Chromium native" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below and your browser should ask you to install it.

 **Note**: installing Wiki Monkey without Tampermonkey is **not** recommended since Chromium's native support is [limited](http://www.chromium.org/developers/design-documents/user-scripts) and some features may not work correctly, as is the case of updates. Besides, plugins that require cross-origin requests will not be available.

### Opera

Wiki Monkey can be installed in two ways: either using Violentmonkey or exploiting Opera's native support for user scripts.

* **Violentmonkey (recommended)**

 Make sure you have installed the [Violentmonkey](https://addons.opera.com/en/extensions/details/violent-monkey) extension.

 Now just click on the link of **one** of the Wiki Monkey configurations from the "Greasemonkey/Tampermonkey/Violentmonkey" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below and your browser should ask you to install it.

* **Native support**

 * For UNIX and Windows, go to: *Opera menu > Settings > Preferences > Advanced > Content > JavaScript options*
 * For Mac, go to: *Opera menu > Preferences > Advanced > Content > JavaScript options*

 In the *User JavaScript folder* field, select the directory where you will install user scripts.

 Now download **one** of the Wiki Monkey configurations from the "Opera native" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below and save it in the folder you've chosen earlier.

 **Note**: installing Wiki Monkey without Violentmonkey is **not** recommended since Opera's native support is [limited](http://www.opera.com/docs/userjs/) and some features may not work correctly, as is the case of updates. Besides, plugins that require cross-origin requests will not be available.

 **Note:** By default, Opera disables user scripts on pages accessed using the HTTPS protocol. If you want to run Wiki Monkey on such pages you will need to enable the [User Javascript on HTTPS](opera:config#UserPrefs|UserJavaScriptonHTTPS) setting in opera:config. In this case you will be prompted to allow the execution of Wiki Monkey the first time you access a secure page in each browsing session.

### Other browsers
It should be possible to install Wiki Monkey in other browsers in ways similar to one of the browsers above. If your browser only supports raw JavaScript files, installing **one** of the Wiki Monkey configurations from the "standalone" column in the [Configurations table](https://github.com/kynikos/wiki-monkey/wiki/Getting-started#configurations-table) further below may work.

## Configurations table
This is the table with the predefined configurations: read the section above for instructions on which link you must choose.

**Warning: although some browsers/extensions make it possible to keep multiple configurations of Wiki Monkey installed together, ensure you have only one enabled at a time.**

Name | Description | Greasemonkey, Tampermonkey, Violentmonkey | Chromium native | Opera native | standalone
-----|-------------|-------------------------------------------|-----------------|--------------|-----------
Editor | Provides only manual-editing aid functions in editor pages | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-editor.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-editor-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-editor-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-editor-standalone.js)
Bot | Editor + automatic operations on list pages | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-bot.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-bot-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-bot-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-bot-standalone.js)
ArchWiki-Editor | Editor + specific tools for [wiki.archlinux.org](https://wiki.archlinux.org/) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikieditor.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikieditor-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikieditor-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikieditor-standalone.js)
ArchWiki-Patrol-Lite | Provides a quick-report function in diff pages of [wiki.archlinux.org](https://wiki.archlinux.org/) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrollite.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikipatrollite-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikipatrollite-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikipatrollite-standalone.js)
ArchWiki-Patrol | ArchWiki-Editor + ArchWiki-Patrol-Lite | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrol.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikipatrol-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikipatrol-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikipatrol-standalone.js)
ArchWiki-Bot | ArchWiki-Patrol + Bot with more specific tools for [wiki.archlinux.org](https://wiki.archlinux.org/) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikibot.user.js) | [install](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikibot-chromium.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikibot-opera.user.js) | [download](https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikibot-standalone.js)

Alternatively, you can [[create your own configuration|Custom configuration]].

**Note**: Plugins that require cross-origin requests are not available for the Chromium-native, Opera-native and standalone versions.

## Updates

* Greasemonkey (Firefox), Tampermonkey (Chromium) and Violentmonkey (Opera) should all be able to update Wiki Monkey automatically. You can check that automatic updates are enabled in the respective extensions' interfaces.

* Chromium's and Opera's native support for user scripts is rather limited and should not be able to update Wiki Monkey. If you want automatic or semi-automatic updates, it is recommended to use Tampermonkey or Violentmonkey as described in the Installation section.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be accessed within some particular pages in the wiki.

See [[Bundled plugins]] for more information.