Here is my recommended setup for Gecko development with git:

- Install mercurial (only needed for its libraries). You probably already have
  it installed. Eventually, this dependency will go away, because the use of
mercurial libraries is pretty limited.
- Use git 2.2.2 or newer, or rebuild an older git with this patch applied:
  https://github.com/git/git/commit/61e704e38a4c3e181403a766c5cf28814e4102e4.
It will make small fetches and pushes much faster.
- Install [git-cinnabar](https://github.com/glandium/git-cinnabar). Just clone
  it somewhere, and put that directory in your `PATH`.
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
- Add remotes for the mercurial repositories you pull from:
```
$ git remote add central hg::https://hg.mozilla.org/mozilla-central -t branches/default/tip
$ git remote add inbound hg::https://hg.mozilla.org/integration/mozilla-inbound -t branches/default/tip
$ git remote set-url --push inbound hg::ssh://hg.mozilla.org/integration/mozilla-inbound
(...)
```
-t branches/default/tip is there to reduce the amount of churn from the old
branches on these repositories. If you want access to all the branch tips, my
recommended setting is the following:
```
$ git config remote.central.fetch +refs/heads/branches/*/tip:refs/remotes/central/*
$ git config remote.inbound.fetch +refs/heads/branches/*/tip:refs/remotes/inbound/*
```
This exposes the branch tips as `refs/remotes/$remote/$branch` instead of
`refs/remotes/$remote/branches/$branch/tip`. You can use a similar setup
without the wildcards if you want the remote branch names to be shorter, such
as:
```
$ git config remote.central.fetch +refs/heads/branches/default/tip:refs/remotes/central/default
$ git config remote.inbound.fetch +refs/heads/branches/default/tip:refs/remotes/inbound/default
```
This exposes the tip of the default branch as `refs/remotes/$remote/default`
instead of `refs/remotes/$remote/branches/default/tip`.
- Setup a remote for the try server:
```
$ git remote add try hg::https://hg.mozilla.org/try
$ git config remote.try.skipDefaultUpdate true
$ git remote set-url --push try hg::ssh://hg.mozilla.org/try
$ git config remote.try.push +HEAD:refs/heads/branches/default/tip
```
- Update all the remotes:
```
$ git remote update
```
This essentially does `git fetch` on all remotes, except try.

With this setup, you can e.g. create new topic branches based on the remote branches:
```
$ git checkout -b bugxxxxxxx inbound/branches/default/tip
```
or
```
$ git checkout -b bugxxxxxxx inbound/default
```
depending on your `remote.inbound.fetch` settings (see above).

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
