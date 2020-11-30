The run number text entry bar in the [[Fetch Tab]] takes a number of patterns which control how runs are fetched. 

### Individual Run Selection

* Select individual runs by specifying a list. For example: "1, 2, 3, 4, 5"
* Accepted deliminators: blank space (" "), comma (","), and semi-colon (";")

### Run Sequence Selection

* Select a continuous range of runs with the dash ("-") deliminator. Example: "1-5".
* The fetching mechanism will refuse to fetch runs which are not of the same type, defaulting to the type which is already fetched, or the first in the list of specified runs. This can be used advantageously when selecting sequences for greater efficiency. 
* Autocomplete: When a run number range is not terminated ("1-"), the range is autocompleted to include all runs until the last run on file. 

### Merging Runs

* Runs are merged either by "adding" or "blocking" sections of the input string. 
    * Adding example: "1+4"
    * Blocking example: "[1, 4]"
* Blocking can be used to automatically merge runs using a range: "[1-5]"
* Adding can also be used to merge a run with a range, but the syntax isn't quite as clear: "1+4-5"
* One can use either brackets ("()"), braces ("{}"), or square brackets ("[]") to indicate blocks. 
* Runs are merged according to the [[bmerged|https://github.com/dfujim/bdata#bmerged]] ruleset. 