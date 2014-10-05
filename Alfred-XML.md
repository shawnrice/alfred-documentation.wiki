## Introduction ##

**This document is valid as of version 2.5 of Alfred.**

Alfred's Script Filters are its most powerful workflow API. They work by
receiving a `{query}` from Alfred and returning a list of results as XML.

This document is an attempt to explain what the many options available in the
XML format do and how they relate to one another.


## Contents ##

- [General notes](#general-notes)
    - [`STDOUT` and `STDERR`](#stdout-and-stderr)
    - [Generating XML](#generating-xml)
- [Alfred's XML feedback format](#alfreds-xml-feedback-format)
    - [Complete example](#complete-example)
    - [Basic example](#basic-example)
    - [Item parameters](#item-parameters)
- [Attribution](#attribution)


## General notes ##

### `STDOUT` and `STDERR` ###

As Script Filters use `STDOUT` to send their results to Alfred as XML, you
**must not** `print`/`echo` or otherwise log any output to `STDOUT` or it will
break the XML, and Alfred will show no results.

`STDOUT` is reserved for sending script results to Alfred. With Script Filters,
it's how you send XML back to Alfred, with other Scripts it's how you send a
`{query}` to the next Action (e.g. a URL to Open URL or a message to Post
Notification).

Anything you output to `STDERR`, on the other hand, will be captured by
Alfred's Workflow Debugger, so use `STDERR` for your debugging messages.

### Generating XML ###

You should probably use library to generate your XML. It's a lot more
finicky that it appears at first glance, and it's fairly easy to create invalid
XML.

Unless your XML is hard-coded (i.e. never changes), it's much safer and
more reliable to use a proper XML library than to try to roll your own.

Almost every language has multiple XML-generation libraries available (or
built in). You may also want to consider using one of the
[libraries](Libraries) designed specifically for writing Alfred workflows.

These all provide convenient methods for generating correct XML output for
Alfred and often many other useful features besides.

## Alfred's XML feedback format ##

### Complete example ###

This is a valid and complete XML result list containing just one result with
all possible options.

<a name="xml-example"></a>
```xml
<?xml version="1.0" encoding="UTF-8"?>
<items>
    <item uid="home" valid="YES" autocomplete="Home Folder" type="file">
        <title>Home Folder</title>
        <subtitle>Home folder ~/</subtitle>
        <subtitle mod="shift">Subtext when SHIFT is pressed</subtitle>
        <subtitle mod="fn">Subtext when FN is pressed</subtitle>
        <subtitle mod="ctrl">Subtext when CTRL is pressed</subtitle>
        <subtitle mod="alt">Subtext when OPT is pressed</subtitle>
        <subtitle mod="cmd">Subtext when CMD is pressed</subtitle>
        <text type="copy">Text when copying</text>
        <text type="largetype">Text for LargeType</text>
        <icon type="fileicon">~/</icon>
        <arg>~/</arg>
    </item>
</items>
```

The first line is the standard XML declaration. If you're generating your own
XML, you should probably use a declaration exactly as shown here and
ensure your XML is encoded as UTF-8 text.

The root element **must** be `<items>` (lines 2 and 16).

The `<items>` element contains one or more `<item>` elements.

### Basic example ###

A minimal, valid result looks like this:

```xml
<item>
    <title>My super title</title>
</item>
```

This will show a result in Alfred with Alfred's blank workflow icon and "My
super title" as its text.

Everything else is optional, but some parameters don't make much sense without
other complementary parameters. Let's have a look.


### Item parameters ###

Some of these parameters are set by attributes of an `<item>` element and
others by child elements.

- [title](#title)
- [subtitle](#subtitle)
- [autocomplete](#autocomplete)
- [arg](#arg)
- [valid](#valid)
- [uid](#uid)
- [type](#type)
- [copy text](#copy-text)
- [large text](#large-text)
- [icon](#icon)


#### title ####

This is the large text shown for each result in Alfred's results list.

This is the only required parameter.


#### subtitle ####

This is the smaller text shown under each result in Alfred's results list.

**Note:** Remember that users can turn off subtitles in Alfred's settings. If
you don't want to confuse minimalists, don't relegate essential information to
the `subtitle`. On the other hand, you could argue that users who think
turning off subtitles is okay deserve what they get…

It's also possible to specify custom subtitles to be shown when a result is
selected and the user presses one of the modifier keys (`⌘`, `⌥`,
`^`, `⇧`, `fn`).

These are specified in the XML file as additional `<subtitle>` elements with
`mod="<key>"` attributes (see lines 6–10 in the [example XML](#xml-example)).


#### autocomplete ####

If the user presses `⇥` on a result, the query currently shown in Alfred's
query box will be expanded to the `autocomplete` value of the selected result.

If the user presses `↩` on a result with [`valid`](#valid) set to `no`, Alfred will expand the
query as if the user pressed `⇥`.

When a user autocompletes a result, Alfred will run the Script
Filter again with the new query.

If no `autocomplete` parameter is specified, using `⇥` on a result will
have no effect.


#### arg ####

This is the "value" of the result that will be passed by Alfred as `{query}`
to the Action(s) or Output(s) your Script Filter is connected to when the
result is "actioned" (i.e. by selecting it and hitting `↩` or using `⌘+NUM`).

Additionally, if you press `⌘+C` on a result in Alfred, `arg` will be copied to
the pasteboard (unless you have set [copy text](#copy-text) for the
item).

Other than being copyable, setting `arg` doesn't make great deal of sense
unless the item is also [valid](#valid).

**Note:** `arg` may also be specified as an attribute of the `<item>`
element, but specifying it as a child element of `<item>` is more flexible:
you can include newlines within an element, but not within an attribute.


#### valid ####

`valid` is an attribute on the `<item>` element and must have the value of
either `YES` or `NO` (or `yes` or `no`: Alfred isn't fussy about the case):

```xml
<item valid="YES">
    ...
</item>
<item valid="NO">
    ...
</item>
```

`valid` determines whether a user can action a result in Alfred's results list
or not (`"YES"` meaning they can). If a result is of [type](#type) `file`, then
the user can still perform File Actions on it (if [arg](#arg) is set to a
valid filepath) by using Alfred's File Action key (`→` by default) even if
the result is not valid (`valid="NO"`).

Specifying `valid="YES"` has no effect if [arg](#arg) isn't set.


#### uid ####

Alfred uses the `uid` to uniquely identify a result and apply its "knowledge"
to it. That is to say, if (and only if) a user hits `↩` on a result with
a `uid`, Alfred will associate that result (well, its `uid`) with its
current query and prioritise that result for the same query in the future.

As a result, in most situations you should ensure that a particular item always
has the same `uid`. In practice, setting `uid` to the same value as `arg`
is often a good choice.

If you omit the `uid`, Alfred will show results in the order in which they
appear in the XML file.


#### type ####

The type of the result. Currently, only `file` and `file:skipcheck` are
supported.

If the `type` of a result is set to `file`, it will enable users to "action"
the item, as in Alfred's file browser, and show Alfred's File Actions (`Open`,
`Open with…`, `Reveal in Finder` etc.) using the default keyboard shortcut set
in `Alfred Preferences > File Search > Actions > Show Actions`.

If the `type` is set to `file:skipcheck`, Alfred won't test to see if the
specified file actually exists. That will save you a tiny bit of time if you're
sure the file exists.

For File Actions to work, [arg](#arg) must be set to a valid filepath,
but it is not necessary for the item to be [valid](#valid).


#### copy text ####

Text that will be copied to the pasteboard if a user presses `⌘+C` on a
result.

Set with `<text type="copy">Copy text goes here</text>` child element of
`<item>`.

If copy text is set, when the user presses `⌘+C`, this will be copied to
the pasteboard and Alfred's window will close. If no copy text is set, the
selected result's [arg](#arg) value will be copied to the pasteboard
and Alfred's window will close. If neither is set, nothing will be copied to
the pasteboard and Alfred's window will close.


#### large text ####

Text that will be displayed in Alfred's Large Type pop-up if a user presses
`⌘+L` on a result.

Set with `<text type="largetype">Large text goes here</text>` child element of
`<item>`.

If no large text is set, when the user presses `⌘+L` on a result, Alfred
will display the current query in its Large Type pop-up.


#### icon ####

There are three different kinds of icon you can tell Alfred to use. Use the
`type` attribute of the `<icon>` XML element to define which type of icon you
want.

##### Image files #####

This is the default. Simply pass the filename or filepath of an image file:

```xml
<icon>icon.png</icon>
```

Relative paths will be interpreted by Alfred as relative to the root of your
workflow directory, so `icon.png` will be your workflow's own icon,
`icons/github.png` is the file `github.png` in the `icons` subdirectory
of your workflow etc.

You can pass paths to `PNG` or `ICNS` files. If you're using `PNG`, you
should try to make them square and ideally 256 px wide/high. Anything bigger
and Alfred will have to resize the icon; smaller and it won't look so good on a
Retina screen.

##### File icons #####

Alternatively, you can tell Alfred to use the icon of a file:

```xml
<icon type="fileicon">/path/to/some/file.pdf</icon>
```

This is great if your workflow lists the user's own files, and makes your
Script Filter work like Alfred's File Browser or File Filters in that by
passing the file's path as the icon, Alfred will show the appropriate icon
for that file.

If you have set a custom icon for, e.g., your Downloads folder, this custom
icon will be shown. In the case of media files that have cover art, e.g. audio
files, movies, ebooks, comics etc., any cover art will not be shown, but rather
the standard icon for the appropriate filetype.

##### Filetype icons #####

Finally, you can tell Alfred to use the icon for a specific filetype by
specifying a [UTI](http://www.escape.gr/manuals/qdrop/UTI.html) as the value
to `icon` and `filetype` as the type:

```xml
<icon type="filetype">public.html</icon>
```

This will show the icon for `HTML` pages, which will be different depending
on which browser you have set as the default.

`filetype` icons are useful if your Script Filter deals with files and
filetypes but you don't have a specific filepath to use as a `fileicon`.

###### Finding a filetype (UTI) ######

If you need to find the UTI for a filetype, Alfred can help you.

Add a File Filter to a workflow, and drag a file of the type you're
interested in into the File Types list in the Basic Setup tab. Alfred will
show the corresponding UTI in the list (in this screenshot, I dragged a
`.py` file into the list):

![File Filter displaying the UTI for Python source files](http://www.deanishe.net/alfred-workflow/_images/screen30_UTI.png "File Filter displaying the UTI for Python source files")

You can also find the UTI of a file (along with much of its other metadata)
by running `mdls /path/to/the/file` in Terminal.


## Attribution ##

This document was adapted from the
[Alfred-Workflow documentation](http://www.deanishe.net/alfred-workflow/xml_format.html),
which is released under the
[creative commons Attribution-NonCommercial licence](https://creativecommons.org/licenses/by-nc/4.0/legalcode).