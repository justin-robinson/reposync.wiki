# CLI Flags
go is so kind as to provide the `-h` and `--help` flags when you use their flags library.

`reposync --help` will show you all flags and what they do
```
Usage of reposync:
  -dir string
    	path to git repos
  -prune
    	prune on git fetch
  -version 
    	prints version number
```

`--dir` specifies the root directory where all of your git repos live.  Remote repos will be cloned here and all existing repos in this folder will be fetched and merged

`--prune` sets the --prune flag when performing git fetch

`--version` prints the version number