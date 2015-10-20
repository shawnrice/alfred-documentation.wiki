Often, you need environmental variables when you write your workflows,especially if you need to know the user's home directory.

Bash has `$HOME` and `$USER`, but you can access the variables from other languages without having to run them as a shell script. See [below](#accessing-environmental-variables) for details.

But first, a warning.

## Alfred's environment is *not* your shell environment ##

Because `launchd` launches all your applications, they do not inherit your shell environment.

In particular, `$PATH` will be `/usr/bin:/bin:/usr/sbin:/sbin` and `$LANG` will be unset.

*Don't* source a user's dotfiles in your workflow: you can't depend on them doing anything (or not doing anything bad).

### `$PATH` ###

When Alfred runs your workflow, `$PATH` will be `/usr/bin:/bin:/usr/sbin:/sbin`.

As a result, any programs you've installed elsewhere (for example, Homebrew installs its programs in `/usr/local/bin`) will need to be specified explicitly, e.g. `/usr/local/bin/node`. It's a good idea to always use the full path anyway, e.g. `/usr/bin/ruby myscript.rb` or `/usr/bin/python myscript.py`, just to be explicit.

### `$LANG` ###

Because `$LANG` and associated locale variables are unset, any program that detects text encoding from the environment (e.g. `pbcopy` and `pbpaste`, Python) will default to ASCII. As a result, a script that works fine in your shell (typically UTF-8 encoding) may choke when run by Alfred.

Set `LC_CTYPE=en_GB.UTF-8` to make such programs behave:

```bash
# Without this line, ASCII is assumed and any non-ASCII gets mangled
export LC_CTYPE=en_GB.UTF-8
pbpaste | grep "@done" | pbcopy
```

## Accessing environmental variables ##

Here's how to access environmental variables in various languages.

### AppleScript ###

### Bash ###

```bash
$HOME
$USER
```

### PHP ###

```php
// home directory
$_SERVER['HOME']
// username
$_SERVER['USER']
```

### Python ###

```python
>>> import os
# home directory
>>> os.environ['HOME']
'/Users/username'
# username
>>> os.environ['USER']
'username'
# missing variable
>>> os.environ['PYTHONPATH']
Traceback (most recent call last):
...
KeyError: 'PYTHONPATH'
# safe version
>>> os.getenv('PYTHONPATH')  # returns None
>>> os.getenv('PYTHONPATH', '/some/default/value')
'/some/default/value'
# test
>>> 'PYTHONPATH' in os.environ
False
```

To access files/directories in a user's home directory, Python also provides
`os.path.expanduser()` and the handy `os.path.expandvars()`:

```python
>>> import os
>>> os.path.expanduser('~/Documents')
'/Users/username/Documents'
>>> os.path.expandvars('$HOME/Library/Logs/workflow-$alfred_workflow_bundleid.log')
'/Users/username/Library/Logs/workflow-io.github.yourname.bundleid.log'
```

### Ruby ###

```ruby
>> ENV["HOME"]
"/Users/username"
>> ENV["USER"]
"username"
```

-----
See also:
* [[Alfred Specific Environmental Variables]]