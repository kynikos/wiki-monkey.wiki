### Browser complains about MIME (Content) type mismatch

Some browsers (reportedly at least QtWebEngine-base ones, as of January 2017)
may complain because GitHub serves the Javascript file with a `text/plain`
Content-type header instead of a more proper `text/javascript`.

You can use [rawgit.com](https://rawgit.com/) as a workaround, for example:

    mw.loader.load('https://cdn.rawgit.com/kynikos/wiki-monkey/v4.0.0/dist/WikiMonkey-ArchWiki.js');

**Note** that in this case you must explicit a version number instead of
"master" in the url (e.g. "4.0.0"), because the StackPath's CDN does not detect
changes, therefore Wiki Monkey will not receive automatic updates: you will
have to do manually update the version number in the url when new versions of
Wiki Monkey are released.

See http://stackoverflow.com/questions/7180099/including-js-from-raw-github-com
for more information.
