Sometimes it will be convenient to create an initial attributes file from an existing results or connectivity results file. This is easily done by editing an existing file (e.g. deleting rows, altering locations, etc.). 

However, there are a couple of pitfalls which need to be avoided:
*  "startTime" and "time" values should be numeric, not in date format (values in results/connectivity results files are in date format)
*  "active" values should be set to FALSE (otherwise an individual's attributes are not written to the connectivity results file when initialized)
*  "alive" values should be set to TRUE (individuals don't come back from the dead)