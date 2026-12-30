An [AutoConfig](https://support.mozilla.org/kb/customizing-firefox-using-autoconfig) script that adds [Kill Process](#kill-process) to Firefox tabs, [Restart](#restart) to Firefox windows, [Debug Extension](#debug-extension) to extension context menus and [Copy Save Path](#copy-save-path) to the downloads context menu, that keeps [URLs with a scheme out of the search engine](#urls-with-a-scheme-are-not-searched), and that makes the save file picker [propose an unused name](#unused-save-names).

## Kill Process
Adds a *Kill Process* menu item below *Unload Tab* in the tab context menu. It kills the tab's content process in the same way as the kill button in `about:processes`, which ends a hung, stuck or thrashing content process.

Killing the process also takes down every other tab and frame that belongs to it. Each affected tab will show the crashed-tab page, from which it can be restored.

The item is hidden for tabs without a content process of their own, such as unloaded tabs and `about:` pages that run in the main process.

![Kill Process in the tab context menu](.media/kill-process.png)

| Pref                                    | Default | Effect                                |
| --------------------------------------- | ------- | ------------------------------------- |
| `browser.tabs.killProcessInContextMenu` | `true`  | Show the item in the tab context menu |

## Restart
Adds a *Restart* menu item above *Quit* in the File menu (<kbd>Alt</kbd>+<kbd>F</kbd>) and in the app menu (☰). By default it asks for confirmation first.

![Restart in the File menu and the app menu](.media/restart.png)

The preferences are the same as Waterfox's.

| Pref                                    | Default | Effect                                           |
| --------------------------------------- | ------- | ------------------------------------------------ |
| `browser.restart_menu.requireconfirm`   | `true`  | Ask for confirmation before restarting           |
| `browser.restart_menu.purgecache`       | `false` | Clear the startup cache, as `about:support` does |
| `browser.restart_menu.showpanelmenubtn` | `true`  | Show the item in the File menu and the app menu  |

## Debug Extension
Adds a *Debug Extension* menu item below *Manage Extension* in the context menu of an extension, both in the extensions panel and on its toolbar button. It opens the extension's toolbox on the Debugger, in the same window as *Inspect* in `about:debugging`.

The item is hidden for disabled extensions and when DevTools are disabled by policy.

| Pref                            | Default | Effect                                       |
| ------------------------------- | ------- | -------------------------------------------- |
| `extensions.debugInContextMenu` | `true`  | Show the item in the extension context menus |

## Copy Save Path
Adds a *Copy Save Path* menu item below *Copy Download Link* in the context menu of the downloads panel, the Library window and `about:downloads`. It copies the local path of the downloaded file, where *Copy Download Link* copies the URL it was downloaded from. With several downloads selected in the Library window, the item reads *Copy Save Paths* and copies one path per line.

The item is hidden when no selected download has a file.

| Pref                                         | Default | Effect                                      |
| -------------------------------------------- | ------- | ------------------------------------------- |
| `browser.download.copySavePathInContextMenu` | `true`  | Show the item in the downloads context menu |

## URLs with a scheme are not searched
Firefox submits URL bar input that it cannot parse as a URL to the default search engine, even when the input starts with a scheme, as with `https://example.com:99999`, whose port is out of range. With this script, input that starts with a scheme, a colon and at least one slash, as in `https://` or `https:/`, and that cannot be fixed up fails to load with Firefox's invalid-address error instead. All other input is searched as before, and the search bar is unaffected.

`keyword.enabled` set to `false` also keeps such input out of the search engine, but disables searching from the URL bar altogether.

| Pref                                  | Default | Effect                                                      |
| ------------------------------------- | ------- | ----------------------------------------------------------- |
| `browser.urlbar.searchExplicitScheme` | `false` | Search for unparseable input with a scheme, as Firefox does |

## Unused save names
Firefox prefills the save file picker with the suggested name even when a file of that name exists in the directory the picker opens in, so accepting the picker's overwrite confirmation by mistake replaces that file. With this script, the picker proposes `name(1).ext` instead, or the first such name that no file has, as Firefox names downloads that it saves without asking. Double extensions such as `.tar.gz` stay together, as in `name(1).tar.gz`. The rename applies to every save picker, including those for downloads and for *Save Page As*.

Only the directory that the picker opens in is checked. A name typed by the user, or a directory chosen in the picker, still gets the picker's own overwrite confirmation.

| Pref                                    | Default | Effect                                           |
| --------------------------------------- | ------- | ------------------------------------------------ |
| `browser.download.saveDialogUniqueName` | `true`  | Propose an unused name in the picker's directory |

## Install
The operator must have superuser access. Changes take effect after Firefox restarts.

`install.sh` lists every known Firefox install it finds in a checklist and installs into the checked ones. It requires `dialog`.

```sh
sudo ./install.sh
```

### Manual install
Find your Firefox binary directory and substitute for `FFDIR`:

```sh
FFDIR=/usr/lib64/firefox
sudo install -m 644 autoconfig.js "$FFDIR/defaults/pref/autoconfig.js"
sudo install -m 644 autoconfig.cfg "$FFDIR/autoconfig.cfg"
sudo install -d -m 755 "$FFDIR/autoconfig"
sudo install -m 644 autoconfig/restart.cfg "$FFDIR/autoconfig/restart.cfg"
sudo install -m 644 autoconfig/kill-process.cfg "$FFDIR/autoconfig/kill-process.cfg"
sudo install -m 644 autoconfig/debug-extension.cfg "$FFDIR/autoconfig/debug-extension.cfg"
sudo install -m 644 autoconfig/copy-save-path.cfg "$FFDIR/autoconfig/copy-save-path.cfg"
sudo install -m 644 autoconfig/url-not-search.cfg "$FFDIR/autoconfig/url-not-search.cfg"
sudo install -m 644 autoconfig/save-unique-name.cfg "$FFDIR/autoconfig/save-unique-name.cfg"
```

## Uninstall

```sh
FFDIR=/usr/lib64/firefox
sudo rm "$FFDIR/defaults/pref/autoconfig.js"
sudo rm "$FFDIR/autoconfig.cfg"
sudo rm "$FFDIR/autoconfig/restart.cfg"
sudo rm "$FFDIR/autoconfig/kill-process.cfg"
sudo rm "$FFDIR/autoconfig/debug-extension.cfg"
sudo rm "$FFDIR/autoconfig/copy-save-path.cfg"
sudo rm "$FFDIR/autoconfig/url-not-search.cfg"
sudo rm "$FFDIR/autoconfig/save-unique-name.cfg"
sudo rmdir "$FFDIR/autoconfig"
```

## Troubleshooting
The scripts report errors in the Browser Console, opened with <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>J</kbd> or from the app menu (☰) under *More Tools* → *Browser Console*.
