# Reposync

Keeps your local git repos inside your `working directory` up to date with our gitlab server.

## NOTE
A common convention here at ACBJ is keep your repos in `~/dev/code`, while this isn't a deal breaker for using this tool it certainly helps you out, as this is the default `working directory` for reposync.  You can override this using reposync as `reposync --dir /the/folder/you/chose/to/use/despite/your/better/judgement`

So what all does this do?

1. Performs a fetch on all git repos inside your `working directory`. A merge will be performed if there aren't any modified files
1. Ensure all remote repos in the bizjournals group are cloned and symlinked ( at the least the repos you have access to)

That's it!

* [Setup](how-to-setup)
* [CLI flags](cli-flags)
* [How does it work](how-does-it-work)