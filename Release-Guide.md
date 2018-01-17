1. make sure the version is set correctly - `Makefile` and `oscap-anaconda-addon.spec`
1. run `make test`, fix errors
1.  run `./create_update_image.sh` and test the result - `update.img`, see https://github.com/OpenSCAP/oscap-anaconda-addon/blob/master/docs/manual/developer_guide.adoc
    - Go through installation until login screen to make sure post-install phase of `oscap-anaconda-addon` is tested.
1. `make potfile`, to update strings in translation template
1. Upload new `potfile` to oscap-anaconda-addon in Zanata.
1. `make po-pull`, to download latest translations from Zanata.
1. `make dist`
1. git tag; git push --tags
1. close github milestone for the release, make sure a milestone for the next version is available
1. upload the resulting tarball to github release
1. bump version for the next release
1. Build and release updated rpm versions for Fedora

![](http://1wkf705fg6e2aisrw22uhig6.wpengine.netdna-cdn.com/files/2013/09/UOiOtakn8ds-600x350.jpg)