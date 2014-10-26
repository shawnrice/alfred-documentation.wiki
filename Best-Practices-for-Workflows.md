
## Contents

- [Images](#images)
- [Data storage](#data-storage)
- [System interpreters and external libraries](#system-interpreters-and-external-libraries)
- [External links](#external-links)


## Images

Use 256px images for icons. They may be PNG or ICNS files.

Always shrink the images with something like [TinyPNG](https://tinypng.com/).


## Data storage

Alfred provides each workflow with a pair of directories for it to store its
data in. These are just "best practices", and Alfred will neither create the
directories for you nor force your workflow to use them.

There are "volatile" (cache) and "non-volatile" (data) directories (see below
for the filepaths). "Volatile" means that the directory may be deleted at any
time, as it's in the user's cache directory for temporary data. "Non-volatile"
means the directory is in the user's settings directory, a more permanent
location.

Basically, your workflow should work *exactly the same* from the user's
perspective (if more slowly) if the cache directory is deleted. Deleting the
data directory should be equivalent to "factory resetting" the workflow,
deleting all user customisation.

Any data you don't want to be deleted (e.g. user-entered data or user
customisation) belong in the data directory.

Temporary data or data cached from an API/other application to make the workflow
faster belong in the cache directory (e.g. log files, cached data from API
calls).

For example, if you wrote a workflow to show weather forecasts for different,
user-specified locations, the forecast data belong in the volatile cache
directory and the list of locations belongs in the non-volatile data directory.

If the cache directory is deleted, the forecast data can be easily recreated
from the API you're using. If the data directory is deleted, the user's list of
locations is gone and the workflow has effectively been "reset".

### Directory locations

- Volatile (i.e. cached data):
  `~/Library/Caches/com.runningwithcrayons.Alfred-2/Workflow Data/<bundle id>`
- Non-Volatile (i.e. saved data):
  `~/Library/Application Support/Alfred 2/Workflow Data/<bundle id>`

These paths are available in the [[Alfred Specific Environmental Variables]] `alfred_workflow_cache` and `alfred_workflow_data`.

**Note:** The cache directory is not managed in any way by Alfred or OS X:
it's up to you to make sure it doesn't end up with gigabytes of data in it.
It's just in a location where it may be deleted at any time.


## System interpreters and external libraries ##

If you intend to distribute your workflow, and your workflow requires external
libraries (e.g. Python libraries from [PyPI][PyPI] or [Ruby gems][rubygems]),
*DO NOT* ask users to install these libraries on their system. Bundle them
with your workflow instead.

It's only possible to install one version of a library at a time in stock Ruby
or Python, so if you install libraries globally, there's a good chance
that your workflow will break some other software doing the same naughty thing
or it will break your workflow.

It's also a good idea to not install 3rd-party libraries in the system
Ruby/Python on your own machine: apart from the fact that you run the same
risk of breaking stuff, it's too easy to forget that they're not standard
libraries and distribute a workflow that doesn't include all its dependencies.

Instead, use [Homebrew][homebrew] to install separate, newer versions of Ruby,
Python, bash etc. in `/usr/local` and use those for your private scripts.

For larger projects, you should probably use [virtualenv][virtualenv] (Python)
or [rvm][rvm] (Ruby) to keep dependencies isolated.

## External Links ##

- [Best Practices thread on the Alfred Forums](http://www.alfredforum.com/topic/307-workflows-best-practices/)

[PyPI]: https://pypi.python.org/pypi
[homebrew]: http://brew.sh
[virtualenv]: http://virtualenv.readthedocs.org/en/latest/
[rvm]: http://rvm.io
[rubygems]: https://rubygems.org
