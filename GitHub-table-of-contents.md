A userscript that adds a table of contents to both readme and wiki pages.

* A draggable popup window is automatically added when rendered markdown is detected; there must be at least three anchors.
* The TOC will refresh while switching between pages, and previewing markdown changes.
* Click and hold on the header to move the TOC window. If it gets moved and you can't get it back, use the keyboard shortcut to reset the position.
* Click on the header icon to toggle the window between the upper right corner and its last position. Or use the keyboard shortcut to toggle the view.
* Each anchor within the rendered markdown will be included in the TOC window.
* Some anchor link text may be truncated, hover over the link to see the full title.
* Click on the arrow next to the anchor link to toggle the sub-group.
* <kbd>Shift</kbd> + Click on the arrow next to the anchor to toggle *all* same level items.
* To modify the "Table of Contents" text, open the userscript addon popup window and look for the "Set Table of Contents Title" setting.
* Keyboard commands:
  * Press <kbd>Esc</kbd> to "hide" the TOC in the upper right corner.
  * Press <kbd>g</kbd> + <kbd>t</kbd>, within one second of each other, to toggle the TOC view.
  * Press <kbd>g</kbd> + <kbd>r</kbd>, within one second of each other, to reset the TOC position.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-toc.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/18344-github-toc) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_TOC).
* Then test it on [this page](https://github.com/sinatra/sinatra).

## Screenshot

![github-toc](https://cloud.githubusercontent.com/assets/136959/14096460/8f05ae3e-f52e-11e5-9194-8506ffb2068e.gif)

## Change Log

### Version 1.2.11 (10/8/2017)

* Update mutation script url.

### Version 1.2.10 (8/22/2017)

* Update to use new header class.

### Version 1.2.9 (5/16/2017)

* Change license to MIT.

### Version 1.2.8 (4/21/2017)

* Update mutation url.

### Version 1.2.5 - 1.2.7 (4/13/2017)

* Switch to using mutations.js.

### Version 1.2.4 (4/4/2017)

* Include Gist pages.

### Version 1.2.3 (3/31/2017)

* Collapse arrow now correctly groups sub-headers.

### Version 1.2.2 (3/25/2017)

* Use pjax event & fix linting.
* Add link to docs.

### Version 1.2.1 (12/28/2016)

* Clean up linting issues.

### Version 1.2.0 (7/29/2016)

* Add z-index to icon ([fixed header style](https://github.com/StylishThemes/GitHub-FixedHeader)) & convert to ES6

### Version 1.1.2 (7/5/2016)

* Arrows will again collapse content.

### Version 1.1.1 (6/6/2016)

* Only clicking on an arrow will toggle the sub-group.

### Version 1.1.0 (6/6/2016)

* <kbd>Shift</kbd> + Click now toggles all same level items.
* Don't show TOC when less than 3 listings.
* Code cleanup.

### Version 1.0.1 (5/25/2016)

* Prevent JS errors on pages with no ".header".

### Version 1.0.0 (3/28/2016)

* Initial commit
