### Clicking on the configuration link does not trigger the installation in Firefox

If clicking on the [[configuration links|Getting started#Installation]] does
not trigger the installation in Firefox, save the target of the link into a
`*.user.js` file, then drag and drop it in a browser window, or open it with
*File → Open File...*: this time you should get the installation popup.

Note that this installation method may prevent you from updating the script in
the future.

### Manual updating does not work

If you notice that Wiki Monkey has been updated upstream but for some reason
you cannot [[update|Getting started#Updates]] your local installation, just
[[re-install|Getting started#Installation]] the script.

### Browser complains about MIME (Content) type mismatch

You have probably installed Wiki Monkey
[as a user script](Getting-started#as-a-wiki-user-script).

Some browsers (reportedly at least QtWebEngine-base ones, as of January 2017)
may complain because GitHub serves the Javascript file with a `text/plain`
Content-type header instead of a more proper `text/javascript`.

You can use [rawgit.com](https://rawgit.com/) as a workaround, for example:

    mw.loader.load('https://cdn.rawgit.com/kynikos/wiki-monkey/v3.0.2/dist/WikiMonkey-ArchWiki-mw.user.js');

**Note** that in this case you must explicit a version number instead of
"master" in the url (e.g. "3.0.2"), because the StackPath's CDN does not detect
changes, therefore Wiki Monkey will not receive automatic updates: you will
have to do manually update the version number in the url when new versions of
Wiki Monkey are released.

See http://stackoverflow.com/questions/7180099/including-js-from-raw-github-com
for more information.
