A userscript that adds a header that can toggle long code and quote blocks in comments

* The block header:
  * Allows the toggling of the long code & quote block views.
  * Includes the code language based on the syntax highlighting class name; if highlighting is not applied, "Block" is used as the default name.
  * Includes the number of lines within the block.
  * Click the header to toggle the view of the content immediately below the header.
  * Use <kbd>Shift</kbd> + Click to toggle all the view of all blocks within the same issue comment.
* Can be used along with the [[GitHub-collapse-markdown]] userscript.
* Use the userscript addon to change these settings (see screenshot below):
  * **"Set GitHub Collapse in Comment Max Lines"** to the number of lines within a block needed to add a header (set to `10` by default).
  * **"Set GitHub Collapse in Comment Initial State"** to `expanded` to not have the blocks initially collapsed (`collapsed` by default).
  * After changing either option, make sure to reload the page (<kbd>Shift</kbd> + <kbd>F5</kbd>) to have the updated setting take effect.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-collapse-in-comment.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/20973-github-collapse-in-comment) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_Collapse_In_Comment).
* Or, you can install it as a browser addon. Check out [Octopatcher](https://github.com/Mottie/Octopatcher)!

## Screenshot

![github-collapse-in-comment](https://cloud.githubusercontent.com/assets/136959/16365968/71ebeeac-3bd4-11e6-970f-b7616347e440.gif)

## Change Log

### Version 1.0.12 (10/8/2017)

* Update mutation script url.

### Version 1.0.11 (5/16/2017)

* Change license to MIT.

### Version 1.0.10 (4/21/2017)

* Update mutation url.

### Version 1.0.7 - 1.0.9 (4/13/2017)

* Switch to using mutations.js.

### Version 1.0.6 (3/25/2017)

* Use pjax & preview events.

### Version 1.0.5 (1/11/2017)

* Clean up "closest" function.
* Use `classList` toggle.

### Version 1.0.4 (10/3/2016)

* Show current state when changing option. See [issue #12](https://github.com/Mottie/GitHub-userscripts/issues/12).

### Version 1.0.3 (10/2/2016)

* Change initial state choices to "collapsed" or "expanded". See [issue #12](https://github.com/Mottie/GitHub-userscripts/issues/12).

### Version 1.0.2 (9/12/2016)

* Beautify.

### Version 1.0.1 (7/30/2016)

* Improve accessibility of header.
* Fix squished collapsed arrow.

### Version 1.0.0 (6/27/2016)

* Initial commit.
