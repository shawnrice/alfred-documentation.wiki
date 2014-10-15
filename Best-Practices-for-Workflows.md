## Images
Use 256px images for icons.

Always shrink the images with something like [TinyPNG](https://tinypng.com/).

## Data storage

Alfred provides each workflow with a pair of directories for it to store its data in. These are just "best practices", and Alfred will neither create the directories for you nor force your workflow to use them.

There are "volatile" (cache) and "non-volatile" (data) directories (see below for the filepaths). "Volatile" basically means that the directory might be deleted at any time (if the user decides to clear his/her caches), whereas the "non-volatile" directory won't be deleted during normal system maintenance.

Use the volatile/cache directory to store temporary data or data that is easily replaced/recreated, such as data your workflow pulls from a web service or application, or generates automatically itself. Use the non-volatile/data directory for user-created data, such as workflow settings or data entered by the user.

### Directory locations

+ Volatile: `~/Library/Caches/com.runningwithcrayons.Alfred-2/Workflow Data/[bundle id]`  
+ Non-Volatile: `~/Library/Application Support/Alfred 2/Workflow Data/[bundle id]`

These paths are available in the [[Alfred Specific Environmental Variables]] `alfred_workflow_cache` and `alfred_workflow_data`.


------
External Links
* [Best Practices thread on the Alfred Forums](http://www.alfredforum.com/topic/307-workflows-best-practices/)