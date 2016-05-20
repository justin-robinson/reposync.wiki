# Config file
Inside your `working directory` (usually `~/dev/code`) create a `.reposync.json` file to whitelist `remote repos` for cloning.  `.reposync.json` needs to be a json object with an object `repos` that contains key-value pairs of repo namespaces and a boolean value of true.  If a repo is not included in the list or its boolean value is false, it will not be cloned.

## Ex
In this example all repos listed except datahub will be cloned

`.reposync.json`
```json
{
  "repos": {
    "bizjournals/api": true,
    "bizjournals/bizjournals": true,
    "bizjournals/bizjadmin": true,
    "bizjournals/bizjzendcore": true,
    "bizjournals/cms": true,
    "bizjournals/scripts": true,
    "bizjournals/datahub": false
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