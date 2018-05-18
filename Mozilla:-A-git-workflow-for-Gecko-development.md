Here is my recommended setup for Gecko development with git:

- If you're on macOS you should just use the homebrew version of git-cinnabar. It will work out of the box. Otherwise you might run into python sadness. (Unsupported bundle version...)
- Install mercurial (only needed for its libraries). You probably already have
  it installed. Eventually, this dependency will go away, because the use of
mercurial libraries is pretty limited.
- Use git 2.2.2 or newer, or rebuild an older git with this patch applied:
  https://github.com/git/git/commit/61e704e38a4c3e181403a766c5cf28814e4102e4.
It will make small fetches and pushes much faster.
- Install [git-cinnabar](https://github.com/glandium/git-cinnabar) (see the
  Setup section in the
  [README](https://github.com/glandium/git-cinnabar/blob/release/README.md#setup)—essentially
  just clone it somewhere, put the path to your local clone in your `PATH`,
  then install the native helper for faster operations).
- Create a git repository for Mozilla code:
```
$ git init gecko
$ cd gecko
```
- Set `fetch.prune` for git-cinnabar to be happier:
```
$ git config fetch.prune true
```
- Set `push.default` to "upstream", which I think allows a better workflow to use
  topic branches and push them more easily:
```
$ git config push.default upstream
```
- Add a remote for the unified Mozilla repository:
```
$ git remote add mozilla hg::https://hg.mozilla.org/mozilla-unified -t bookmarks/central
$ git remote set-url --push mozilla hg::ssh://hg.mozilla.org/integration/mozilla-inbound
(...)
```
`-t bookmarks/central` is there to reduce the amount of churn from all the branches
on this repository. You can add other branches such as with additional `-t` flags.
Or you can add a refspec for all the bookmarks from that repository:
```
$ git config remote.mozilla.fetch +refs/heads/bookmarks/*:refs/remotes/mozilla/*
```
This exposes the bookmarks as `refs/remotes/mozilla/$bookmark` instead of
`refs/remotes/mozilla/bookmarks/$bookmark`.
- Setup a remote for the try server:
```
$ git remote add try hg::https://hg.mozilla.org/try
$ git config remote.try.skipDefaultUpdate true
$ git remote set-url --push try hg::ssh://hg.mozilla.org/try
$ git config remote.try.push +HEAD:refs/heads/branches/default/tip
```
- Assuming you have `watchman` installed, set up your local git hook to make `git status` and friends faster:
```
$ mv .git/hooks/fsmonitor-watchman.sample .git/hooks/query-watchman
$ git config core.fsmonitor .git/hooks/query-watchman
```
- Update all the remotes:
```
$ git remote update
```
This essentially does `git fetch` on all remotes, except try.

With this setup, you can e.g. create new topic branches based on the remote branches:
```
$ git checkout -b bugxxxxxxx mozilla/bookmarks/central
```
or
```
$ git checkout -b bugxxxxxxx mozilla/central
```
depending on your `remote.mozilla.fetch` settings (see above).

When you're ready to test your code on try, create a commit with the [try
syntax](https://wiki.mozilla.org/ReleaseEngineering/TryServer#How_to_push_to_try),
then just do:
```
$ git push try
```
This will push whatever your checked-out branch is, to the try server (thanks
to the refspec in `remote.try.push`).

When you're ready to push to an integration branch, remove any try commit.
Assuming you were using the topic branch from above, and did set `push.default`
to "upstream", push with:
```
$ git checkout topic-branch
$ git pull --rebase
$ git push
```

But, this is only one possibility. You're essentially free to pick your own
preferred workflow. Just keep in mind that we generally prefer linear history
on integration branches, so prefer rebase to merge (and, git-cinnabar doesn't
support pushing merges yet). I'd recommend setting the `pull.ff` configuration
to "only", by the way.

Please note that rebasing something you pushed to e.g. try may leave dangling
mercurial metadata in your git clone. `git cinnabar fsck` will tell you about
them, but won't do anything about them, at least currently. Eventually, there
will be a `git-gc`-like command.

Please report any issue you encounter in the comments, or, if they are
git-cinnabar related, [on
github](https://github.com/glandium/git-cinnabar/issues/new).

## Other Tips

Checking out a changset from try:
```
$ git cinnabar fetch try <changeset>
```
