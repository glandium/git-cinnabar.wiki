As you may or may not know, I have been [working on this
project](http://glandium.org/blog/?p=3382) for quite some time, but actually
really started [the most critical parts](http://glandium.org/blog/?p=3405) a
couple months ago.  After having [looked for (and chosen) a new
name](http://glandium.org/blog/?p=3497) for what was a prototype project, it's
now time for a very first release.

So what is this all about?

Cinnabar is the common natural form in which mercury can be found on Earth. It
contains mercury sulfide and its powder is used to make the vermillion pigment.

What does that have to do with [git](http://git-scm.com/)?

Hint: mercury.

Git-cinnabar is a git remote helper (you can think of that as a plugin) to
interact with mercurial repositories. It allows to clone, pull and push from/to
mercurial remote repositories, using git.

Numerous such tools already exist. Where git-cinnabar stands out is that it
doesn't use a local mercurial clone under the hood (unlike all the existing
other such tools), and is close to an order of magnitude faster to clone a
repository like [mozilla-central](http://hg.mozilla.org/mozilla-central) than
the [git-remote-hg](https://github.com/felipec/git-remote-hg) that used to be
shipped as a contrib to git.

I won't claim it is exempt of problems and limitations, which is why it's not a
1.0. I'm however confident enough with its state to make the first "official"
release.

[Get it on github](https://github.com/glandium/git-cinnabar).

If you've been using the prototype, you can actually continue to use that clone
and update it. Github conveniently keeps things working after a rename. You can
update the remote url if you feel like it, though.

If you are a Gecko developer, you can take a look at [a possible
workflow](Mozilla%3A-A-git-workflow-for-Gecko-development).
