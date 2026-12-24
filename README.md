# wufle.github.io

Lets Android and iPhone open shared mark links (`https://wufle.github.io/chompchamp/#mark=...`) in the
[ChompChamp](https://github.com/wufle/chompchamp) app. `.well-known/assetlinks.json` holds the Android app's name and the
fingerprint of its signing certificate; `.well-known/apple-app-site-association` lists the iOS app
(`UT985LBA5K.au.chompchamp`) for the `/chompchamp/` page. Both have to be at the root of the site. `.nojekyll` makes
GitHub Pages serve them.
