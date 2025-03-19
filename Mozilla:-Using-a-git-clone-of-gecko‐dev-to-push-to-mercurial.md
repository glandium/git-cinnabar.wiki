The following setup requires version 0.7.0 or higher of git-cinnabar.

- Clone mozilla-unified
```
$ git -c cinnabar.graft=https://github.com/mozilla/gecko-dev clone hg::https://hg.mozilla.org/mozilla-unified && cd mozilla-unified
```

Now, you're mostly done setting things up. Check out the [git workflow for
Gecko development](Mozilla%3A-A-git-workflow-for-Gecko-development) for how to
work from there.
