# Wiki publication

GitHub requires a first page to be saved through its web interface before the separate wiki Git repository can be cloned. Create the initial Home page at [the project wiki](https://github.com/ahmershahdev/slotsheaf/wiki). Then run the following from this repository's root with authenticated GitHub CLI:

```powershell
.\scripts\publish-wiki.ps1
.\scripts\publish-wiki.ps1 -Push
```

The first command prepares the pages in a temporary wiki clone for review. The second publishes the Home page, sidebar, current roadmap, architecture, design, security and verification documents. Existing unrelated pages are preserved. Canonical content lives in the repository's docs directory. Update and republish after milestone changes and during final release documentation.
