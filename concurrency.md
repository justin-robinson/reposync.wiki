# Concurrency
All git operation are performed in parallel, but we don't want all of our repos syncing at once.  We solve this with a [resource pool][1] that limits concurrent git operations to 10.  The pool contains [wrappers][3] for [git repo][4] operations 

Snippet from [lib/reposync.go][2]
```go
// create our resource pool of 10 git resources
gitResourcePool = pool.NewGitResourcePool(10)

// pull all git folders already in the output directory
for _, f := range files {
	go func(repo gitRepo) {
		// get a resource out of the pool
		resource := gitResourcePool.Borrow()

		// use the resource to perform a git pull
		r.Output <- resource.Pull(repo, r.Prune)

		// give the resource back
		gitResourcePool.Return(resource)

		return
	}(newGitRepo(r.Directory, f.Name(), ""))
}

// clone all repos from upstream
for _, repoUrl := range r.RepoUrls {
	go func(repo gitRepo) {

		// get a resource out of the pool
		resource := gitResourcePool.Borrow()

		// use the resource to perform a git clone
		r.Output <- resource.Clone(repo)

		// give the resource back
		gitResourcePool.Return(resource)
		
		return
	}(newGitRepo(r.Directory, "", repoUrl))
}

```

[1]: https://github.com/justin-robinson/reposync/blob/master/lib/pool/gitResourcePool.go
[2]: https://github.com/justin-robinson/reposync/blob/master/lib/reposync/reposync.go
[3]: https://github.com/justin-robinson/reposync/blob/master/lib/pool/gitResource.go
[4]: https://github.com/justin-robinson/reposync/blob/master/lib/git/repo.go
