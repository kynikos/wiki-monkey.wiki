This [ArchWiki](https://wiki.archlinux.org/)-specific plugin tries to:

* update links to archlinux.org to use HTTPS
* change external links pointing to wiki.archlinux.org to normal internal
  links
* change external links pointing to Wikipedia to proper interwiki links
* change external links pointing to official package pages to instances of
  `Template:Pkg`
* change external links pointing to AUR package pages to instances of
  `Template:AUR`
* change external links pointing to bug-report pages to instances of
  `Template:Bug`

It also displays warnings for links that cannot be fixed automatically.

## Configuration options and default values

* `enabled`: `true`
* `editor_menu`: `["Text plugins", "Fix external links"]`
