### 1.16.1
* Fixed the default configurations that 1.14.3 broke
* Removed the ArchWikiDeprecateFaq plugin (task completed)

### 1.16.0
* **Dropped support for Scriptish**
* Added support for cross-domain plugins in Opera through the Violentmonkey extension
* Bugfixes
* Changes to the API

### 1.15.1
* Bugfixes
* API additions

### 1.15.0
* Added a filter to Special:NewPages similar to the one in Special:RecentChanges
* Log: it is now possible to save it to a file and hide info-level messages. Also, working links are now output when mentioning articles or web pages in general
* Added interface to FixBacklinkFragments plugin for specifying the target title
* Added plugin to replace FAQ template on wiki.archlinux.org
* API additions and changes
* Bugfixes and code improvements

### 1.14.7
* Bugfix

### 1.14.6
* Changes to Interlanguage module API
* Changes to SynchronizeInterlanguageLinks plugin configuration
* Bugfixes

### 1.14.5
* The bot now doesn't stop if it encounters a protected page, but bypasses it with a warning
* Bugfixes

### 1.14.4
* Bugfixes

### 1.14.3
* The bot now has the same plugins available wherever it appears
* Bugfixes

### 1.14.2
* Bugfixes

### 1.14.1
* The SynchronizeInterlanguageLinks plugin will now just emit a warning in case of conflicts
* Bugfixes
* Additions to the API

### 1.14.0
* The FixBacklinkFragments plugin now also supports Template:Related and Template:Related2 in wiki.archlinux.org
* Added FixLinkFragments plugin: available in the editor, checks all the fragments in internal links; also supports Template:Related and Template:Related2 in wiki.archlinux.org
* Added ArchWikiSummaryToRelated plugin: available in the editor, starts the conversion discussed in <https://wiki.archlinux.org/index.php/Help_talk:Style/Article_summary_templates#Deprecation_of_summaries_and_overviews>
* The bot now marks unchanged pages in blue (changed pages are green)
* Bugfixes
* Additions to the API

### Previous releases
No changes recorded here before 1.14.0, see the [commit history](https://github.com/kynikos/wiki-monkey/commits/master), the [milestones](https://github.com/kynikos/wiki-monkey/issues/milestones?state=closed) or use the [compare interface](https://github.com/kynikos/wiki-monkey/compare).