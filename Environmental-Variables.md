Often, you need environmental variables when you write your workflows,
especially if you want to get proper paths.

Bash has `$HOME` and `$USER`, but you can access the variables from other
languages without having to run them as a shell script.

## AppleScript ##

## Bash ##

````
$HOME
````

````
$USER
````

## PHP ##

```php
// home directory
$_SERVER['HOME']
// username
$_SERVER['USER']
```

## Python ##

```python
>>> import os
# home directory
>>> os.environ['HOME']
'/Users/username'
# username
>>> os.environ['USER']
'username'
```

To access files/directories in a user's home directory, Python also provides the
`os.path.expanduser()` function:

```python
>>> import os
>>> os.path.expanduser('~/Documents')
'/Users/username/Documents'
```

...

## Ruby ##

-----
See also:
* [[Alfred Specific Environmental Variables]]