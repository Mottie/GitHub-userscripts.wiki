A userscript that toggles all expanders when one expander is shift-clicked

* This userscript works on repository commit, release and pull request pages.
* Using <kbd>Shift</kbd> + Click on an expander toggle all visible expanders on the page.
* The script was inspired by this thread: https://github.com/dear-github/dear-github/issues/193.
* Example page: https://github.com/torvalds/linux/commits/master (<kbd>Shift</kbd> + click on the commit title ellipsis).
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-toggle-expanders.user.js) to install from GitHub, or install from [GreasyFork](https://greasyfork.org/en/scripts/23303-github-toggle-expanders).

## Screenshot

![github-toggle-expanders](https://cloud.githubusercontent.com/assets/136959/18611934/23386722-7d10-11e6-81b2-60db18079849.gif)

## Change Log

### Version 1.0.6 (5/16/2017)

* Change license to MIT.

### Version 1.0.5 (5/14/2017)

* Update to work in releases pages; thanks [@darkred](https://github.com/darkred)!

### Version 1.0.4 (3/25/2017)

* Fix linting.

### Version 1.0.3 (1/11/2017)

* Clean up "closest" function.
* Use `classList` toggle.

### Version 1.0.2 (9/29/2016)

* Target selectors inside of commit lists. Fixes [issue #8](https://github.com/Mottie/GitHub-userscripts/issues/8).

### Version 1.0.0 - 1.0.1 (9/17/2016)

* Initial commit.
* Fix URL.
