## Images
Use 256px images for icons.

Always shrink the images with something like [TinyPNG](https://tinypng.com/).

## Data storage

Alfred provides each workflow with a pair of directories for it to store its data in. These are just "best practices", and Alfred will neither create the directories for you nor force your workflow to use them.

There are "volatile" (cache) and "non-volatile" (data) directories (see below for the filepaths). "Volatile" means that the directory may be deleted at any time, as it's in the user's cache directory for temporary data. "Non-volatile" means the directory is in the user's settings directory, a more permanent location.

Basically, your workflow should work *exactly the same* from the user's perspective (if more slowly) if the cache directory is deleted. Deleting the data directory should be equivalent to "factory resetting" the workflow, deleting all user customisation.

Any data you don't want to be deleted (e.g. user-entered data or user customisation) belong in the data directory.

Temporary data or data cached from an API/other application to make the workflow faster belong in the cache directory (e.g. log files, cached data from API calls).

For example, if you wrote a workflow to show weather forecasts for different, user-specified locations, the forecast data belong in the volatile cache directory and the list of locations belongs in the non-volatile data directory.

If the cache directory is deleted, the forecast data can be easily recreated from the API you're using. If the data directory is deleted, the user's list of locations is gone and the workflow has effectively been "reset".

### Directory locations

+ Volatile (i.e. cached data): `~/Library/Caches/com.runningwithcrayons.Alfred-2/Workflow Data/[bundle id]`  
+ Non-Volatile (i.e. saved data): `~/Library/Application Support/Alfred 2/Workflow Data/[bundle id]`

These paths are available in the [[Alfred Specific Environmental Variables]] `alfred_workflow_cache` and `alfred_workflow_data`.

**Note:** The cache directory is not managed in any way by Alfred or OS X: it's up to you to make sure it doesn't end up with gigabytes of data in it. It's just in a location where it may be deleted at any time.


------
External Links
* [Best Practices thread on the Alfred Forums](http://www.alfredforum.com/topic/307-workflows-best-practices/)