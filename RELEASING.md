# Publishing updates
Install from [the release ZIP](https://github.com/GenexMarketingGit/flooringdesigner/releases/latest/download/nano-floor-designer.zip). Existing installations need to install the first updater-enabled version once in the same directory.
WordPress checks Update URI as part of normal plugin update checks; automatic installation respects site auto-update settings. In multisite, checks require the updater to be loaded on the main site/network admin.
Update Version header and version constant, add CHANGELOG section, commit and push, then run `./release.sh VERSION --dry-run` and `./release.sh VERSION`. The release ZIP and update.json are both uploaded before publishing.
