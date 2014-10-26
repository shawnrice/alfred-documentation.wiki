

Alfred, as of v2.5 build254(?), provides environmental variables that are useful for workflows.

**Note:** Alfred, like all other Cocoa applications, does not inherit its
environment from your shell, i.e. `.bashrc`, `.profile` etc. are *not*
sourced.

If your workflow script runs from the command line, but not within Alfred, it's
likely due to the different environments. In particular, check your `$PATH` and
be sure to test your script with the same interpreter as Alfred uses, e.g.
call `/usr/bin/python myscript.py`, not just `python myscript.py` from the
shell.

## Accessing the variables ##

How you access these environmental variables varies by language:

### AppleScript ###

```applescript
log (system attribute "alfred_version")
log (system attribute "alfred_workflow_bundleid")
...
```

### Bash ###

```bash
echo $alfred_version
echo $alfred_workflow_bundleid
...
```

### PHP ###

```php
echo $_SERVER['alfred_version'];
echo $_SERVER['alfred_workflow_bundleid'];
...
```

### Python ###

```python
import os

print os.environ['alfred_version']
print os.environ['alfred_workflow_bundleid']
...
```

### Ruby ###

```ruby
puts ENV['alfred_version']
puts ENV['alfred_workflow_bundleid']
...
```

## Available environmental variables ##

### `alfred_version`

The current version of Alfred, e.g. `2.5.1`. This may be useful for
enabling/disabling workflow features only supported by newer versions.

### `alfred_version_build`

The current build of Alfred, e.g. `308`.  This may be useful for
enabling/disabling workflow features only supported by newer versions.

### `alfred_workflow_bundleid`

The unique identifier of the running workflow, e.g.
`net.deanishe.alfred-test`. This is set in the Details tab of the workflow
settings in Alfred Preferences.

You don't have to give your workflow a Bundle Id, and it needn't be in
reverse domain name notation format (as in the example), but a Bundle Id is
necessary, for example, for your workflow's
[cache and data directories](./Best-Practices-for-Workflows#data-storage), and
most workflow libraries will not work without one.

### `alfred_workflow_data`

The running workflow's data directory, e.g. `~/Library/Application Support/Alfred 2/Workflow Data/net.deanishe.alfred-test`.

This is where your workflow should save its permanent data (e.g. user settings,
API keys). See the [Best Practices](./Best-Practices-for-Workflows#data-storage)
page for more information.

### `alfred_workflow_cache`

The running workflow's cache directory, e.g. `~/Library/Caches/com.runningwithcrayons.Alfred-2/Workflow Data/net.deanishe.alfred-test`.

This is where your workflow should store any temporary or cache data (e.g.
log files). See the [Best Practices](Best-Practices-for-Workflows#data-storage)
page for more information.

### `alfred_workflow_uid`

The running workflow's UID, e.g. `user.workflow.0A0DA75E-0DFE-4DA4-95EF-FAC2C95C124E`.
Basically, this is the name of the directory in which Alfred has installed
the workflow.

### `alfred_workflow_name`

The running workflow's name, e.g. `My Test Workflow`. The name of the workflow
as shown in the workflow list in Alfred Preferences and set in the Details
tab of workflow settings.

### `alfred_theme_subtext`

The user's setting for subtext visibility (set in Alfred Preferences >
Appearance > Options).

| Value |                            Meaning                             |
|-------|----------------------------------------------------------------|
|     0 | Always show subtext                                            |
|     1 | Only for Alternative Actions (i.e. when a modifier is pressed) |
|     2 | Only for Selected Result                                       |
|     3 | Never show subtext                                             |

**Note:** These values, like all environmental variables, are strings, not
integers.

### `alfred_theme_background`

The theme background's color (in rgba format), e.g. `rgba(255,255,255,1.00)`.


### `alfred_preferences`

The path to the base directory where Alfred's preferences are stored, e.g.
`~/Dropbox/Config/Alfred 2/Alfred.alfredpreferences`. The
`Alfred.alfredpreferences` "file" is a package, i.e. a directory that Finder
shows as a single file. Right-click and select "Show Package Contents" to
poke around inside it.


### `alfred_preferences_localhash`

This is the identifier for machine-specific preferences, e.g.
`3b199235f622c5e93b5731756e19867edfb2f354`. It is the name of a directory
contained within `Alfred.alfredpreferences/preferences/local/`.

Machine-specific settings, such as theme, are stored within this directory.

### `alfred_theme`

The UID of the current Alfred theme, e.g.
`alfred.theme.custom.DE3D17CA-64A2-4B42-A3F6-C71DB1201F88`. The theme is
actually defined in the file
`Alfred.alfredpreferences/preferences/appearance/prefs.plist`. Unfortunately,
as Alfred stores colours as serialised objects, there isn't a whole lot you
can do with the contents of this file.
