# Config file
Inside your `working directory` (usually `~/dev/code`) create a `.reposync.json` file to whitelist `remote repos` for cloning.  `.reposync.json` needs to be a json object with an object `repos` that contains key-value pairs of repo namespaces and a boolean value of true.  If a repo is not included in the list or its boolean value is false, it will not be cloned.

## Ex
In this example all repos listed except datahub will be cloned

`.reposync.json`
```json
{
  "source": {
    "type": "gitlab",
    "url": "https://gitlab.com/api/v3/",
    "token": "xxxxxxxxxxxxxxxxxxxx",
    "repos": {
      "justin-robinson/reposync": true,
      "justin-robinson/scoop": true
    }
  }
}
```

## FAQ
---
**Q:** Why is "repos" not just an array?

**A:** Searching through key-value pairs is faster than searching through an array.

---
**Q:** What happens if I don't create a `.reposync.json`?

**A:** All bizjournals `remote repos` will be cloned