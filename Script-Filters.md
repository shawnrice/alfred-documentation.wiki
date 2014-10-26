A script filter is a workflow [[input object|Input Object]] that dynamically creates a list of options defined through [[Alfred's XML|Alfred XML]].

## The Anatomy of a Script Filter
![A Blank Script Filter](https://raw.githubusercontent.com/shawnrice/alfred-documentation/master/screenshots/script-filters/blank-script-filter.png)

#### Keyword
The keyword that is used to invoke the script filter.

#### with space
Whether or not Alfred should wait for a trailing space before calling the script filter.

What this means in practice is that if your script filter doesn't require an argument, Alfred will run
the script when its query partially matches the script filters's keyword and show the script filter's
results in its results list.

If `with space` is selected, when you hit `⇥` on your script filter's result to autocomplete it,
Alfred will add a space.

#### Argument
Whether or not the script filter takes an optional or required argument.

#### Placeholder Title
The text shown in the "Title" space before the script filter is run.

#### Placeholder Subtext
The text shown in the "subtext" space before the script filter is run.

#### "Please Wait" Subtext
The text shown in the "subtext" space as the script filter is being run the first time.

#### Language
The coding language of the script in the Script box.

#### Escaping
Which characters will be escaped when the argument is passed to the script.
The exact options you need to select vary from language to language. Please see
[[Escaping query]] for more information.

#### Script
The code to run when the script filter is executed.

## How a script filter works
When a user finishes typing the keyword the script is run if the script filter's `Argument` is set either to `No Argument` or `Argument Optional`. It isn't run for `Argument Required` until the user starts to type an argument. If the `Argument` is set to `No Argument`, then the script filter will not be run again on subsequent keystrokes.

Alfred re-runs the script filter with each subsequent keystroke after each script is done. Let me re-phrase: Alfred runs the script with the argument after each run is completed. So, once the user types `keyword a`, the script filter runs with the argument `a`. If the user keeps typing `keyword argu` and as the first run of the script finishes, then the results for `keyword a` will be displayed as the script is re-run with the argument `argu`.

------
See also:
* [[Alfred XML]]

-----
External Links:
* [Script Filters on official Alfred Documentation](http://support.alfredapp.com/workflows:config:inputs-script-filter)