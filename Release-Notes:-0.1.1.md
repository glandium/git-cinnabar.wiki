0.1.1 is a one-bugfix release fixing an issue where git-cinnabar could be
confused if commands were started from a subdirectory of the repository. It
*might* be the cause for corruptions leading to issues such as the impossibility
to push.

If you do encounter failures [please report
them](https://github.com/glandium/git-cinnabar/issues). Please also paste the
output of `git cinnabar fsck`.
