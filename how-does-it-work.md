# How does it work?

## Figure out what `working directory` and what `remote repos`
For reference look at [main.go][1]

1. Parse all [cli flags](cli-flags)
1. Determine the `working directory` via `--dir` cli flag or use the default `~/dev/code` if `--dir` was not specified
1. Load the [config file](config-file)
1. Get all `remote repos` in the bizjournals group
1. Whitelist `remote repos` from repos listed in the [config file](config-file), if the [config file](config-file) exists

## Sync
For reference look at [reposync.go][2]

1. Load all filenames inside `working directory`. These filenames are not ensured to be git repos at this point
1. Verify filenames to be `repos`
1. Perform a fetch on each of the `repos`.
1. If no local modifications to the `repos`, perform a merge.
1. Clone all non-existent `remote repos` into the `working directory`
1. Initialize `git flow init -d` with default options
1. Checkout the develop branch

## [Concurrency](concurrency)


[1]: https://github.com/justin-robinson/reposync/blob/master/main.go
[2]: https://github.com/justin-robinson/reposync/blob/master/lib/reposync/reposync.go
