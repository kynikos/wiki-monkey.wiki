## Installation

### Firefox
Make sure you have installed **either** the [Scriptish](https://addons.mozilla.org/en-US/firefox/addon/scriptish/) extension (recommended) **or** the [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/) extension.

Now just click on the link of **one** of the Wiki Monkey configurations from the "Scriptish/Greasemonkey/Tampermonkey" column in the Configurations table further below and your browser should ask you to install it.

### Chromium
Wiki Monkey can be installed in two ways: either using Tampermonkey or exploiting Chromium's native support for user scripts.

* **Tampermonkey (recommended)**

 Make sure you have installed the [Tampermonkey](https://chrome.google.com/webstore/detail/dhdgffkkebhmkfjojejmpbldmpobfkfo) extension.

 Now just click on the link of **one** of the Wiki Monkey configurations from the "Scriptish/Greasemonkey/Tampermonkey" column in the Configurations table further below and your browser should ask you to install it.

 **Note**: Chromium will first ask you whether you want to install the script with the native support or through Tampermonkey: of course you need to choose the latter by clicking on OK.

 **Warning: Recent versions of Tampermonkey seem not to be able to install Wiki Monkey (and other scripts?) by simply opening them in the browser, crashing in the attempt.** If you experience this issue, please confirm the bug report [here](https://github.com/kynikos/wiki-monkey/issues/101). While I'm investigating it, you can still successfully install Wiki Monkey in Tampermonkey this way:
 1. Open the *install* link with another browser/HTTP-client and copy the content of the script
 2. In Chromium, go to *Tools* > *Extensions*
 3. Click on Tampermonkey's *Options*
 4. Click on the tab in the top-right corner with the little icon for installing new scripts
 5. Paste the content of the script in the *Editor*'s text area
 6. Click on the *Save* icon on the top-left corner of the *Editor* and confirm with *OK*

 Wiki Monkey should be working at this point.

* **Native support**

 Just click on the link of **one** of the Wiki Monkey configurations from the "Chromium native" column in the Configurations table further below and your browser should ask you to install it.

 **Note**: installing Wiki Monkey without Tampermonkey is **not** recommended since Chromium's native support is still [limited](http://www.chromium.org/developers/design-documents/user-scripts) and some features may not work correctly, as is the case of updates. Besides, plugins that require cross-origin requests will not be available.

### Opera
* For UNIX and Windows, go to: *Opera menu > Settings > Preferences > Advanced > Content > JavaScript options*
* For Mac, go to: *Opera menu > Preferences > Advanced > Content > JavaScript options*

In the *User JavaScript folder* field, select the directory where you will install user scripts.

Now download **one** of the Wiki Monkey configurations from the "Opera" column in the Configurations table further below and save it in the folder you've chosen earlier.

**Note:** By default, Opera disables user scripts on pages accessed using the HTTPS protocol. If you want to run Wiki Monkey on such pages you will need to enable the [User Javascript on HTTPS](opera:config#UserPrefs|UserJavaScriptonHTTPS) setting in opera:config. In this case you will be prompted to allow the execution of Wiki Monkey the first time you access a secure page in each browsing session.

### Other browsers
It should be possible to install Wiki Monkey in other browsers in ways similar to one of the browsers above. If your browser only supports raw JavaScript files, installing **one** of the Wiki Monkey configurations from the "standalone" column in the Configurations table further below may work.

## Configurations table
This is the table with the predefined configurations: read the section above for instructions on which link you must choose.

**Warning: although it is possible to keep multiple configurations of Wiki Monkey installed together, make sure to enable only one at a time.**

<table>
<tr>
<th>Name</th>
<th>Description</th>
<th>Scriptish/Greasemonkey/Tampermonkey</th>
<th>Chromium native</th>
<th>Opera</th>
<th>standalone</th>
</tr>
<tr>
<td>Editor</td>
<td>Provides only manual-editing aid functions in editor pages</td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-editor.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-editor-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-editor-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-editor-standalone.js">download</a></td>
</tr>
<tr>
<td>Bot</td>
<td>Editor + automatic operations on list pages</td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-bot.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-bot-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-bot-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-bot-standalone.js">download</a></td>
</tr>
<tr>
<td>ArchWiki-Editor</td>
<td>Editor + specific tools for <a href="https://wiki.archlinux.org/">wiki.archlinux.org</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikieditor.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikieditor-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikieditor-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikieditor-standalone.js">download</a></td>
</tr>
<tr>
<td>ArchWiki-Patrol-Lite</td>
<td>Provides a quick-report function in diff pages of <a href="https://wiki.archlinux.org/">wiki.archlinux.org</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrollite.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikipatrollite-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikipatrollite-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikipatrollite-standalone.js">download</a></td>
</tr>
<tr>
<td>ArchWiki-Patrol</td>
<td>ArchWiki-Editor + ArchWiki-Patrol-Lite</td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikipatrol.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikipatrol-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikipatrol-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikipatrol-standalone.js">download</a></td>
</tr>
<tr>
<td>ArchWiki-Bot</td>
<td>Bot + specific tools for <a href="https://wiki.archlinux.org/">wiki.archlinux.org</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/WikiMonkey-archwikibot.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/chromium/WikiMonkey-archwikibot-chromium.user.js">install</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/opera/WikiMonkey-archwikibot-opera.user.js">download</a></td>
<td><a href="https://raw.github.com/kynikos/wiki-monkey/master/src/configurations/standalone/WikiMonkey-archwikibot-standalone.js">download</a></td>
</tr>
</table>

Alternatively, you can [[create your own configuration|Custom configuration]].

**Note**: Plugins that require cross-origin requests are not available for the Chromium-native, Opera and standalone versions.

## Updates

### Firefox (Scriptish)
Open Firefox's *Add-ons Manager* (*Tools -> Add-ons*), select *User Scripts*, right-click on Wiki Monkey and choose *Find Updates*.

If you want to enable **automatic updates**, choose *Show More Information* instead, then set *Automatic Updates* to *On*.

Scriptish's perferences are available in Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting the *Extensions* tab.

### Firefox (Greasemonkey)
**Note**: Experimental feature: please check periodically for new releases, and in case Wiki Monkey is not updated please report a bug [here](https://github.com/kynikos/wiki-monkey/issues).

Greasemonkey should enable automatic updates by default, you can check opening Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting *User Scripts*, right-clicking on *Wiki Monkey* and verifying *Automatic check for updates* is ticked.

Greasemonkey's perferences are available in Firefox's *Add-ons Manager* (*Tools -> Add-ons*), selecting the *Extensions* tab.

### Chromium (Tampermonkey)
Tampermonkey should enable automatic updates by default, you can check opening *Tools -> Extensions*, selecting Tampermonkey's options, selecting the *Settings* tab and verifying the settings for *Check Interval* in the *Script Update* section.

### Chromium (native)
Chromium's native support for user scripts is rather limited and should not be able to update Wiki Monkey. If you want automatic or semi-automatic updates, it is recommended to use Tampermonkey as described in the Installation section.

### Opera (native)
Due to how user scripts are installed in Opera, there is currently no way to have automatic or semi-automatic updates, you will have to check periodically and reinstall the script when a new version is released.

## Usage

Wiki Monkey's functions are provided by plugins whose interfaces can be accessed within some particular pages in the wiki.

See [[Bundled plugins]] for more information.