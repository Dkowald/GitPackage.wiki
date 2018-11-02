# Welcome to the GitPackage wiki!

GitPackage aims to use Git Repositories in a similar way as NuGet packages.

This is NOT a full-fledged package manager.
There's no inter-package dependencies, and it only handles simple version strings.

This simplicity makes it far easier to understand how GitPackage behaves; at the expense of more robust 
package management tasks.

## When to use GitPackage
Best used with git repositories that consist of simple content file(s).
The Git repository should use [tags (lightweight or annotated)](https://git-scm.com/book/en/v2/Git-Basics-Tagging) for versioning.