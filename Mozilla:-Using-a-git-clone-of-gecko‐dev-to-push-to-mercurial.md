The following setups require version 0.5.3 or higher of git-cinnabar.

- Add a remote for the mozilla-unified repository
```
$ git remote add unified hg::https://hg.mozilla.org/mozilla-unified
```

- Enable git-cinnabar grafting mode:
```
$ git config cinnabar.graft true
```

- Then pull from all remotes:
```
$ git remote update
```

Now, you're mostly done setting things up. Check out the [git workflow for
Gecko development](Mozilla%3A-A-git-workflow-for-Gecko-development) for how to
work from there.
