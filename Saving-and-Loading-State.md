# Save

Save the state of the program to a [[yaml|https://en.wikipedia.org/wiki/YAML]] file. This human-readable and easily parse-able. This allows one to re-load the state of the program and continue working from a previous state of the analysis. 

This largely sets the visible fields: inputs, outputs, displays; and does not set a few internal variables which may cause failures of some features.

# Load

Load the state from a saved yaml file. First clears all runs, then re-loads the selected ones. 