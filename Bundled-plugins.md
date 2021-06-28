Wiki Monkey's functions are provided by plugins which can be operated within
some particular pages in the wiki.

## Editor pages

Interface: [[Menu|Usage#menu-interface]]

These plugins will automate some repetitive modifications of the source text of
the article open for editing, as if you were performing them manually, so you
will still be able to preview the changes and do other modifications before
saving the page manually.

**Warning: Always preview and verify the correctness of the edited text before
saving the page. Also examine the messages in the log at the bottom of Wiki
Monkey's interface.**

Generic plugins:

* [[Expand contractions|Plugin:-ExpandContractions]]
* [[Fix section links|Plugin:-FixFragments]]
* [[Fix external section links|Plugin:-FixLinkFragments]]
* [[Squash multiple line breaks|Plugin:-MultipleLineBreaks]]
* [[RegExp substitution|Plugin:-SimpleReplace]]
* [[Sync interlanguage links|Plugin:-SynchronizeInterlanguageLinks]]

ArchWiki-specific plugins:

* [[Fix header|Plugin:-ArchWikiFixHeader]]
* [[Fix headings|Plugin:-ArchWikiFixHeadings]]
* [[Fix external links|Plugin:-ArchWikiFixLinks]]
* [[Use code templates|Plugin:-ArchWikiNewTemplates]]

## List pages

Interface: [[Bot|Usage#bot-interface]]

These plugins are used by Wiki Monkey's bot, which executes their functions
automatically on lists of pages. Currently it supports:

* *Category* pages
* *Special:WhatLinksHere* pages
* *Special:LinkSearch*
* other list pages under *Special:SpecialPages*

**Warning: A bot is not a "fire-and-forget" tool, you should always make sure
to keep an eye on what it is doing, since the algorithm it is using may not
take into consideration particular cases that should be exempted or treated in
a different manner. Also remember to examine the messages in the log at the
bottom of Wiki Monkey's interface.**

* [[Fix links to specific sections of the target article|Plugin:-FixBacklinkFragments]]
* [[RegExp substitution|Plugin:-SimpleReplace]]
* [[Synchronize interlanguage links|Plugin:-SynchronizeInterlanguageLinks]]

## Special pages

Interface: [[Menu|Usage#menu-interface]]

These plugins just execute generic automatic functions and can be used from
*Special:SpecialPages*.

* [[Fix double redirects|Plugin:-FixDoubleRedirects]]
* [[Update category tree|Plugin:-UpdateCategoryTree]]

ArchWiki-specific plugins:

* [[Sort a list of users|Plugin:-ArchWikiSortContacts]]

## Recent Changes and New Pages

Interface: [[Filter|Usage#filter-interface]]

These plugins are filters that can be applied to the Recent Changes and New
Pages pages.

* [[Recent Changes filter|Plugin:-ArchWikiRCFilter]] (ArchWiki-specific)
* [[New Pages filter|Plugin:-ArchWikiNPFilter]] (ArchWiki-specific)

## Server-aided

These plugins require the [[Server/Client version|Server-Client version]] and
may make use of any interface type.

* [[Bookmarks|Plugin:-Bookmarks]]

## Miscellaneous

* [[Watchlist|Plugin:-Watchlist]]
