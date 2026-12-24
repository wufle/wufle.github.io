# wufle.github.io

Lets Android open shared mark links (`https://wufle.github.io/chompchamp/#mark=...`) in the
[ChompChamp](https://github.com/wufle/chompchamp) app. `.well-known/assetlinks.json` holds the app's name and the
fingerprint of its signing certificate; it has to be at the root of the site. `.nojekyll` makes GitHub Pages serve it.
