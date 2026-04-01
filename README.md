# v2rayNG Android Builds

Automated Android builds of [v2rayNG](https://github.com/2dust/v2rayNG).

## Website
[https://elijahclid.github.io/v2rayNG-releases/](https://elijahclid.github.io/v2rayNG-releases/)

## How it works
- GitHub Actions clones the upstream `2dust/v2rayNG` repository
- Builds release APKs for arm64-v8a, armeabi-v7a, x86
- Publishes to GitHub Releases
- Website fetches releases via API

## Manual build
Actions → Build v2rayNG Android → Run workflow → enter a release tag.
