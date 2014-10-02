Wiki Monkey's functions are provided by plugins which can be operated within some particular pages in the wiki.

## Editor pages

These plugins will automate some repetitive modifications of the source text of the article open for editing, as if you were performing them manually, so you will still be able to preview the changes and do other modifications before saving the page manually.

**Warning: Always preview and verify the correctness of the edited text before saving the page. Also examine the messages in the log at the bottom of Wiki Monkey's interface.**

* [[Fix header|Plugin: Fix header]]
* [[Fix headings|Plugin: Fix headings]]
* [[Fix external links|Plugin: Fix external links]]
* [[Use code templates|Plugin: Use code templates]]
* [[Fix section links|Plugin: Fix section links]]
* [[Expand contractions|Plugin: Expand contractions]]
* [[Squash multiple line breaks|Plugin: Squash multiple line breaks]]
* [[Convert summary to related|Plugin: Convert summary to related]]
* [[RegExp substitution|Plugin: RegExp substitution]]
* [[Fix external section links|Plugin: Fix external section links]]
* [[Sync interlanguage links|Plugin: Sync interlanguage links]]
* [[Fix old AUR links|Plugin: Old AUR links]]
* [[Update package templates|Plugin: Update package templates]]

## Diff pages

These plugins base their actions on diff pages.

* [[Quick report|Plugin: Quick report]]

## List pages

These plugins are used by Wiki Monkey's bot, which executes their functions automatically on lists of pages. Currently it supports:

* *Category* pages
* *Special:WhatLinksHere* pages
* *Special:LinkSearch*
* other list pages under *Special:SpecialPages*

Read [[this page|Bot interface]] for a description of Wiki Monkey's bot interface.

**Warning: A bot is not a "fire-and-forget" tool, you should always make sure to keep an eye on what it is doing, since the algorithm it is using may not take into consideration particular cases that should be exempted or treated in a different manner. Also remember to examine the messages in the log at the bottom of Wiki Monkey's interface.**

* [[RegExp substitution|Plugin: RegExp substitution]]
* [[Fix links to specific sections of the target article|Plugin: Fix backlink fragments]]
* [[Synchronize interlanguage links|Plugin: Sync interlanguage links]]
* [[Replace old-style direct AUR package links with Template:AUR|Plugin: Old AUR links]]
* [[Check packages linked with Pkg/AUR templates and possibly update them|Plugin: Update package templates]]

## Special pages

These plugins just execute generic automatic functions and can be used from *Special:SpecialPages*.

* [[Update category tree|Plugin: Update category tree]]
* [[Fix double redirects|Plugin: Fix double redirects]]

## Recent Changes and New Pages

These plugins are filters that can be applied to the Recent Changes and New Pages pages.

* [[Default filter|Plugin: Default filter]]