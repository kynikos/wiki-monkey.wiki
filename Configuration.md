You can access Wiki Monkey's configuration interface in your wiki account's
preferences, under the "Wiki Monkey" tab.

A JSON object is used to configure Wiki Monkey: it is displayed in the big
text area. Above the text area you can find some buttons:

* *Save:* saves the changes, which will be available for the pages that will
  be loaded/refreshed from that moment.
* *Reset:* resets the text area to the currently saved configuration.
* *Defaults:* requests a "factory-reset" of the configuration; it can be
  confirmed by clicking on *Save*, or discarded by doing anything else, like
  refreshing the page or clicking on *Reset*, or undoing the changes in the
  text area.
* *Import:* lets load a configuration from a file.
* *Export:* lets save the configuration to a file.

Below the text area you can see Wiki Monkey's version and a list of the
installed plugins, including any disabled ones.

## Configuration object

The configuration object's root level is a dictionary whose keys define the two
main sections of Wiki Monkey's functions: "Mods" and "Plugins".

### Mods

Under this main key, the functions that modify MediaWiki's behavior can be
configured: they are grouped under some keys that refer to the group of pages
where they will work:

* **General**
  * `heading_number_style`: use a string to define a CSS rule to apply to the
    index number of section headings; set to `false` to disable the feature.

* **Editor:**
  * `disable_edit_summary_submit_on_enter`: set to `true` to suppress the
    default browser behavior of saving a page when, usually accidentally,
    pressing Enter in the Summary field of an editor page; set to `false` to
    preserve the default functionality.
  * `scroll_to_first_heading`: set to `true` to make an editor page scroll
    automatically to the title heading after opening it.

* **RecentChanges:**
  * `hide_rollback_links`: set to `true` to hide the rollback links to avoid
    involuntary clicking on them; set to `false` to preserve the default
    functionality.

* **Contributions:**
  * `hide_rollback_links`: set to `true` to hide the rollback links to avoid
    involuntary clicking on them; set to `false` to preserve the default
    functionality.

### Plugins

Under this main key, the installed plugins can be configured: they are grouped
under some keys that refer to the group of pages where they will be shown:

* **Bot:** [[Bundled plugins#list-pages]]
* **Diff:** [[Bundled plugins#diff-pages]]
* **Editor:** [[Bundled plugins#editor-pages]]
* **NewPages:** [[Bundled plugins#recent-changes-and-new-pages]]
* **RecentChanges:** [[Bundled plugins#recent-changes-and-new-pages]]
* **Special:** [[Bundled plugins#special-pages]]

Under each of these keys you can find all the plugins represented by a unique
ID string, which in turn maps to an array with the plugin's configuration
parameters. Deleting an entry or modifying its ID will result in the entry with
the original ID being recreated at the next page reload with the default
values. If you want to disable a plugin, read the following section.

#### Plugin's configuration array

Each plugin is configured with a 3-item array:

1. The first item is a string with the name of the plugin.
2. The second item can be:
   * an array of strings: for the [[Menu|Usage#menu-interface]] interface it
     represents the "path" in the submenus, with the last item being the label
     that the plugin will be installed with; for all the other interfaces, only
     the last item is used (i.e. you should use only one item), which is the
     label that the plugin will be installed with.
   * the `null` value: this will disable the plugin.
3. The third item is the argument that will be passed to the plugin when
   executing it, useful for customizing its behavior.
