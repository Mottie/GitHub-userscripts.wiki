A userscript that adds a button to insert RTL text blocks in comments

* It only works on issue & gist comment pages.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-rtl-comments.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/20542-github-rtl-comment-blocks) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_RTL_Comment_Blocks).

## Screenshot

![github-rtl-comments](https://cloud.githubusercontent.com/assets/136959/16100976/ce7d1070-3327-11e6-91bd-403e75e679bd.gif)

## Change Log

### Version 1.2.10 (10/8/2017)

* Update mutation script url.

### Version 1.2.9 (5/16/2017)

* Change license to MIT.

### Version 1.2.8 (4/21/2017)

* Update mutation url.

### Version 1.2.5 - 1.2.7 (4/13/2017)

* Switch to using mutations.js.

### Version 1.2.4 (3/25/2017)

* Use pjax event & move caret code.

### Version 1.2.2 (1/11/2017)

* Clean up "closest" function.

### Version 1.2.1 (12/28/2016)

* Clean up linting issues.

### Version 1.2.0 (6/24/2016)

* Include in Gists comments.
* Reduce update calls on preview.

### Version 1.1.1 (6/16/2016)

* Remove `unicode-bidi` setting on RTL content.
* Apply formatting after comment edit.

### Version 1.1.0 (6/15/2016)

* Replace `&rlm;` and `&lrm;` within markdown with a div.
* Include `unicode-bidi:isolate;`
* Force LTR inside code blocks.
* Start using some ES6 code.
* See https://github.com/dear-github/dear-github/issues/147 for details.

### Version 1.0.0 (6/13/2016)

* Initial commit
