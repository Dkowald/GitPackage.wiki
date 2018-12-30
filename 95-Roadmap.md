# Items in the ToDo bucket.

## Re-factor build process.
Now have core functionality understood. 
Should revisit design to get a cleaner build script.

## Cache and Project folder.
1. Easier support so users can change where repositories are cloned.
2. Easier support so users can change where work-trees are checked-out
3. Doc to describe 

## Look at removing need for git CLI.
There is a .net library [GitSharp](https://github.com/henon/GitSharp)
which may allow me to remove dependency on external git.exe
Need to revisit, last time I looked GitSharp didn't support work trees.

## Try to write unit tests.
Need to be able to run msbuild from code.
Found [blog](https://daveaglick.com/posts/running-a-design-time-build-with-msbuild-apis)
of David Glick, he wrote [Buildalyzer](https://github.com/daveaglick/Buildalyzer)
maybe I can use that.