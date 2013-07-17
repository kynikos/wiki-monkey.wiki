This plugin is specific to <https://wiki.archlinux.org/>.

This plugin tries to:

* update links to archlinux.org to use HTTPS
* change external links pointing to wiki.archlinux.org to normal internal articles
* change external links pointing to Wikipedia to proper interwiki links
* change external links pointing to a official package pages to instances of Template:Pkg
* change external links pointing to a AUR package pages to instances of Template:AUR
* change external links pointing to a bug report pages to instances of Template:Bug

It also displays warnings for links that cannot be fixed automatically.

## [[Custom configuration]]

This plugin cannot be customised, so you will have to pass a `null` value to the third argument in the configuration array.