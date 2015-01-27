* Ensure the version number is correct in `CHANGELOG`, `bower.json` and `package.json`.
* Run `grunt jshint` and verify there are no errors.
* Run `grunt concat uglify` to generate new versions in `dist/`
* `git tag -a x.y.z; git push --tags`
* `npm publish`
* Run `s3cmd put --recursive --acl-public src examples s3://stage-apps.npr.org/newscast/` to update published examples
* Iterate version number in files listed above.