[[GitHub-code-colors]] | [[GitHub-custom-hotkeys]] | GitHub-font-preview | [[GitHub-image-preview]] | [[GitHub-issue-comments]] | [[GitHub-issue-counts]] | [[GitHub-issue-highlighter]] | [[GitHub-table-of-contents]] | [[GitHub-title-notification]] | [[GitHub-toggle-wiki-sidebar]] | [[Gist-to-dabblet]]

# GitHub Font Preview

A userscript that adds a font file preview

* This script adds the ability to preview fonts & glyphs.
* Currently ony OpenType (otf), TrueType (ttf) and Web Open (woff; not woff2) font formats are supported.
* [opentype.js](http://opentype.js.org/) is used for font rendering and the preview code has been blatantly copied from the [font inspector](http://opentype.js.org/font-inspector.html) and [glyph inspector](http://opentype.js.org/glyph-inspector.html) demos (Copyright © 2015 Frederik De Bleser; MIT license).
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-font-preview.user.js) to install from GitHub, or install from [GreasyFork](https://greasyfork.org/en/scripts/20479-github-font-preview).
* After installing, try the userscript on this page: [Font-Awesome](https://github.com/FortAwesome/Font-Awesome/tree/master/fonts).

## Screenshot

![github-font-preview](https://cloud.githubusercontent.com/assets/136959/15997539/fac278ca-30fa-11e6-8ecf-7e95f5ff9694.gif)

## Change Log

#### Version 1.0.2 (6/12/2016)

* Add UI improvements
  * Add loading indicator.
  * Toggle arrows & points in glyph preview.
  * Toggle glyph index/unicode.
  * Increase font size of glyph index/unicode.
  * Add color to pagination.
  * Increase size of glyph blocks.
  * Prevent glyph data from displaying "undefined" values.

#### Version 1.0.1 (6/11/2016)

* Show "Undefined" for empty font tables; usually the Font Variations (`fvar`) table.

#### Version 1.0.0 (6/11/2016)

* Initial commit
