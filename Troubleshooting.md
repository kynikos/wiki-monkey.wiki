## Wiki Monkey doesn't start

If you are using the server-aided
[[Server/Client version|Server-Client version]]:

1. If using a systemd service, check for errors in `journalctl`.
2. Try to start the server directly on the command-line to read possible errors
   in the output.
3. Make sure to have generated the SSL certificate and properly set its path
   (and its key's path) in the configuration file.
4. Make sure to have installed the SSL certificate in the browser.

For both the [[Server/Client version|Server-Client version]] and
[[Standalone version]]:

1. Make sure to not have made Javascript syntax errors in the common.js page.
2. Check for errors in the browser console.

If none of these tips helped to solve the problem you are very welcome to
open a support ticket on the
[issue tracker](https://github.com/kynikos/wiki-monkey/issues).
