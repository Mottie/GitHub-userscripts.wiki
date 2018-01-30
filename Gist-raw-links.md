Add a button that contains a list of gist raw file links

* This userscript works on pages that show gist snippets.
* Clicking on the "Raw urls" link will open a dropdown that will load in a list of raw file urls.
* Use the raw file link to open the url in a new tab or save it.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/gist-raw-links.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/29888-gist-raw-links) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/Gist_Raw_Links).

## Screenshot

![](https://cloud.githubusercontent.com/assets/136959/26271446/8201b800-3ccb-11e7-82d7-db0754df31ec.gif)

## Change Log

### Version 0.1.7 (2018-01-30)

* Update GM4 polyfill.

### Version 0.1.6 (2017-12-30)

* Show error message if request fails.

### Version 0.1.5 (2017-12-14)

* Add GM4 polyfill & update assets.
* Switch to select menu. Now using a modifier + click works as expected

### Version 0.1.4 (2017-06-03)

* Fix linting issues.

### Version 0.1.3 (2017-05-20)

* Always provide newest version url. Fixes [issue #18](https://github.com/Mottie/GitHub-userscripts/issues/18).

### Version 0.1.0 - 0.1.2 (2017-05-19)

* Initial commit.
* Fix clicking on raw urls. See [issue #17](https://github.com/Mottie/GitHub-userscripts/issues/17).
* Add z-index to dropdown. See [issue #17](https://github.com/Mottie/GitHub-userscripts/issues/17).
