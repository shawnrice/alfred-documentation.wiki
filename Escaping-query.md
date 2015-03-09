If your Run Script or Script Filter accept an argument, you add this to the Script box with the `{query}` macro.

Alfred expands `{query}` to the query entered by the user or the output from the previous script.

It's important to set the Escaping options correctly, otherwise the script will fail when passed certain input. The options you should select also vary between languages.

In all cases, it's safest to embed `{query}` as `"{query}"` (i.e. not `'{query}'` or `'''{query}'''` or as a [heredoc][heredoc] etc.) in your script, as Alfred can correctly escape the double quotes, but offers no escaping option for single quotes or heredoc delimiters etc.

This being the case, if you haven't used `"{query}"`, there is always the possibility that some input will break your script because Alfred doesn't appropriately escape `{query}`.


## AppleScript ##


## Bash ##

```bash
query="{query}"
```

Escaping options:

- Backquotes
- Double Quotes
- Backslashes
- Dollars


## PHP ##

```php
$query = "{query}";
```

Escaping options:

- Double Quotes
- Backslashes
- Dollars


## Python ##

```python
query = "{query}"
```

Escaping options:

- Double Quotes
- Backslashes


## Ruby ##


[heredoc]: http://tldp.org/LDP/abs/html/here-docs.html