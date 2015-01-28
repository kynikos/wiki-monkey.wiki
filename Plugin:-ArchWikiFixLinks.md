This [ArchWiki](https://wiki.archlinux.org/)-specific plugin tries to:

* update links to archlinux.org to use HTTPS
* change external links pointing to wiki.archlinux.org to normal internal
  articles
* change external links pointing to Wikipedia to proper interwiki links
* change external links pointing to a official package pages to instances of
  Template:Pkg
* change external links pointing to a AUR package pages to instances of
  Template:AUR
* change external links pointing to a bug report pages to instances of
  Template:Bug

It also displays warnings for links that cannot be fixed automatically.

## Configuration

This plugin cannot be customised, so you will have to set a `null` value as the
third item in the [[configuration]] array.
