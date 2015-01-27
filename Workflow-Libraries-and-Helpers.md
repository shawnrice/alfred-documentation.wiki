Many libraries and helpers have been created to aid in workflow development. Most of the libraries are aimed at generating XML for script filters, but they may also have other features.

Here is a short list:

This is a list of some of the libraries available for writing Alfred workflows
(and specifically Script Filters).

Bear in mind that a library may not be up-to-date with regard to
support for newer Alfred Script Filter features (e.g. copy and large text,
custom modifier subtitles).

- [AppleScript](#applescript)
- [Bash](#bash)
- [Go](#go)
- [PHP](#php)
- [Python](#python)
- [Ruby](#ruby)
- [Rust](#rust)

|Name|Language|Author|XML|Extended XML[*](#extended-xml)|Last Updated
|---|---|---|---|---|---|
|[Alfred-Workflow](#alfred-workflow)|Python|Dean Jackson|✓|✓| Jan 2015 |
|[Workflows](http://dferg.us/workflows-class/)|PHP|David Ferguson|✓| | Jun 2013 |
|[qWorkflow](https://github.com/qlassiqa/qworkflow)|AppleScript|ursanrazvan|✓| | May 2013 |
|[Bash Workflow Handler](https://github.com/markokaestner/bash-workflow-handler)|Bash|\_mk\_|✓| | Nov 2013 |
|[Alfred2-Ruby-Template](http://zhaocai.github.io/alfred2-ruby-template)|Ruby|zhauwu|✓| | Mar 2013 |
|[Alfredo](https://github.com/springest/alfredo)|Ruby|Dennis Paagman|✓| | Apr 2013 |
|[goAlfred](https://github.com/raguay/goAlfred)|Go|raguay|✓| | Sep 2014  |
|[alfred-rs](https://github.com/kballard/alfred-rs)|Rust|Kevin Ballard|✓|✓| Oct 2014 |

<a name="extended-xml"></a>
\* Extended XML includes support for [copy][copytext] and [large text][largetext],
and [custom modifier subtitles][customsubs].


## AppleScript ##


## Bash ##


## Go ##


## PHP ##


## Python ##

### [Alfred-Workflow](http://www.deanishe.net/alfred-workflow/) ###

[![Build Status](https://travis-ci.org/deanishe/alfred-workflow.svg?branch=master)](https://travis-ci.org/deanishe/alfred-workflow)
[![Coverage Status](https://img.shields.io/coveralls/deanishe/alfred-workflow.svg)](https://coveralls.io/r/deanishe/alfred-workflow?branch=master)
[![Latest Version](https://pypip.in/version/Alfred-Workflow/badge.svg?text=version)](https://pypi.python.org/pypi/Alfred-Workflow/)
[![License](https://pypip.in/license/Alfred-Workflow/badge.svg)](https://pypi.python.org/pypi/Alfred-Workflow/)


Supports all features of Alfred 2.6. • OS X 10.6+ • Python 2.6 and 2.7

#### Main features ####

- Catches and logs workflow errors for easier development and support
- "Magic" arguments to help development/debugging
- Auto-saves settings
- Super-simple data caching
- Fuzzy search/filtering with diacritic folding
- Keychain support for secure storage of passwords, API keys etc.
- Simple generation of Alfred feedback (XML output)
- Easily launch background tasks (daemons) to keep your workflow responsive
- Input/output decoding for handling non-ASCII text
- Lightweight web API with [Requests](http://docs.python-requests.org/en/latest/)-like interface
- Auto-update workflows from GitHub repos

See the [documentation](http://www.deanishe.net/alfred-workflow/) for
installation and usage instructions.

[Here](https://github.com/deanishe/alfred-workflow#workflows-using-alfred-workflow)'s
a list of some workflows based on Alfred-Workflow.

## Ruby ##


## Rust ##

### [alfred-rs](https://github.com/kballard/alfred-rs) ###

[![Build Status](https://travis-ci.org/kballard/alfred-rs.svg?branch=master)](https://travis-ci.org/kballard/alfred-rs)

Provides support for serializing workflow items, including XML-safe output. Primarily intended to support my own workflows, the eventual goal is to provide any functionality that makes writing workflows more convenient.


## Helpers
[Alfred Bundler](http://shawnrice.github.io/alfred-bundler) by The Alfred Bundler Team

A dependency downloader framework that uses shared assets.

Native support for AppleScript, Bash, PHP, Python, Ruby. Other languages can still use it.

[copytext]: Alfred-XML#copy-text
[largetext]: Alfred-XML#large-text
[customsubs]: Alfred-XML#subtitle