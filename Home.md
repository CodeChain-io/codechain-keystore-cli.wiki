
Common
-------

1. Bump the version(version is in the package.json and index.ts)
    * Compatible with the previous version : increase the minor version
    * Not compatible with the previous version : increase the major version
1. Make a tag
1. Push to GitHub
1. yarn build(we only deploy built js files)
# How to deploy

npm
-------

1. yarn publish
1. See https://www.npmjs.com/package/codechain-keystore-cli

binary
--------

1. Run `./build-binaries`
1. Upload `binaries/*.zip` to the git release page
  1. https://github.com/CodeChain-io/codechain-keystore-cli/releases

Caution!
* If you publish new version, npm or yarn set the version as `latest` tag.
* If you published an old version with patch, you should change `latest` tag.