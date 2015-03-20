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

* [[Fix section links|Plugin:-FixFragments]]
* [[Expand contractions|Plugin:-ExpandContractions]]
* [[Squash multiple line breaks|Plugin:-MultipleLineBreaks]]
* [[RegExp substitution|Plugin:-SimpleReplace]]
* [[Fix external section links|Plugin:-FixLinkFragments]]
* [[Sync interlanguage links|Plugin:-SynchronizeInterlanguageLinks]]

ArchWiki-specific plugins:

* [[Fix header|Plugin:-ArchWikiFixHeader]]
* [[Fix headings|Plugin:-ArchWikiFixHeadings]]
* [[Fix external links|Plugin:-ArchWikiFixLinks]]
* [[Use code templates|Plugin:-ArchWikiNewTemplates]]
* [[Convert summary to related|Plugin:-ArchWikiSummaryToRelated]]
* [[Fix old AUR links|Plugin:-ArchWikiOldAURLinks]]
* [[Update package templates|Plugin:-ArchWikiUpdatePackageTemplates]]

## Diff pages

Interface: [[Menu|Usage#menu-interface]]

These plugins base their actions on diff pages.

* [[Quick report|Plugin:-ArchWikiQuickReport]] (ArchWiki-specific)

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

Generic plugins:

* [[RegExp substitution|Plugin:-SimpleReplace]]
* [[Fix links to specific sections of the target article|Plugin:-FixBacklinkFragments]]
* [[Synchronize interlanguage links|Plugin:-SynchronizeInterlanguageLinks]]

ArchWiki-specific plugins:

* [[Replace old-style direct AUR package links with Template:AUR|Plugin:-ArchWikiOldAURLinks]]
* [[Check packages linked with Pkg/AUR templates and possibly update them|Plugin:-ArchWikiUpdatePackageTemplates]]

## Special pages

Interface: [[Menu|Usage#menu-interface]]

These plugins just execute generic automatic functions and can be used from
*Special:SpecialPages*.

* [[Update category tree|Plugin:-UpdateCategoryTree]]
* [[Fix double redirects|Plugin:-FixDoubleRedirects]]

## Recent Changes and New Pages

Interface: [[Filter|Usage#filter-interface]]

These plugins are filters that can be applied to the Recent Changes and New
Pages pages.

* [[Recent Changes filter|Plugin:-ArchWikiRCFilter]] (ArchWiki-specific)
* [[New Pages filter|Plugin:-ArchWikiNPFilter]] (ArchWiki-specific)
