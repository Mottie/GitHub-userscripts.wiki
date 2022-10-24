A userscript adds a copy to clipboard button on hover of markdown code snippets

* A button is added each `pre` formatted code block in markdown pages.
* Clicking the button will copy the contents of the code block to the clipboard.
* Buttons are not added to subdomains of GitHub, e.g. help.github.com, because the clipboard script is not loaded on those pages by default.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-copy-code-snippet.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/37307-github-copy-code-snippet) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_Copy_Code_Snippet).

## Screenshot

![](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/images/github-copy-code-snippet.gif)

## Change Log

### Version 0.3.10 (2022-10-24)

* Update dependencies

### Version 0.3.9 (2022-02-24)

* Copy code snippet now only enabled for Gists.

### Version 0.3.8 (2021-07-21)

* Update mutation script.

### Version 0.3.7 (2021-01-31)

* Update mutation script.

### Version 0.3.6 (2020-07-23)

* Remove blue class. Closes [issue #119](https://github.com/Mottie/GitHub-userscripts/issues/119).

### Version 0.3.5 (2019-02-16)

* Update GitHub icon.

### Version 0.3.4 (2019-01-28)

* Update mutation script.

### Version 0.3.3 (2018-10-05)

* Update mutation script.

### Version 0.3.2 (2018-05-17)

* Update mutation script.

### Version 0.3.1 (2018-05-10)

* Update mutation script.

### Version 0.3.0 (2018-05-01)

* Use new clipboard-copy element.
* Target all code in comments.

### Version 0.2.3 (2018-04-09)

* Update mutation script url.

### Version 0.2.2 (2018-04-02)

* Stop using `:any` selector (See https://caniuse.com/#feat=css-matches-pseudo).

### Version 0.2.1 (2018-01-28)

* Fix compatibility with [GitHub Toggle Code Wrap](https://github.com/StylishThemes/GitHub-Dark-Script) userscript. Fixes [issue #35](https://github.com/Mottie/GitHub-userscripts/issues/35).

### Version 0.2.0 (2018-01-24)

* Code blocks are no longer wrapped. Fixes [issue #35](https://github.com/Mottie/GitHub-userscripts/issues/35).

### Version 0.1.0 (2018-01-12)

* Initial commit
