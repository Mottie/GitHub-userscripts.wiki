A userscript that makes some lists & markdown tables sortable

* This userscript makes the following content sortable, and examples
  * Any tables inside of markdown - https://github.com/Mottie/GitHub-userscripts
  * The repos you contribute to & your repos list - https://github.com/
  * Organization repos - https://github.com/jquery
  * Organization members - https://github.com/orgs/jquery/people
  * Overview pinned & popular repos - https://github.com/addyosmani
  * User repos - https://github.com/addyosmani?tab=repositories
  * User Stars
    * https://github.com/addyosmani?tab=stars
    * https://github.com/stars/sindresorhus
  * User Followers
    * https://github.com/addyosmani?tab=followers
    * https://github.com/sindresorhus/followers
    * https://github.com/sindresorhus/followers/you_know
  * User Following
    * https://github.com/addyosmani?tab=following
    * https://github.com/sindresorhus/following
    * https://github.com/sindresorhus/following/you_know
  * Stars list - https://github.com/stars
  * Watching list - https://github.com/watching
* The script uses tinysort:
  * So only a ascending or descending sort of the list can be applied.
  * The only way to reset the sort is to reload the page.
  * Sorting of dates will work if all dates are within the same year; *dates that span years will not sort properly* - this is a limitation of the tinysort plugin.
* The sort *only applies to the elements on the current page*; lists that continue on to other pages are not included.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-sort-content.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/21373-github-sort-content) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_Sort_Content).

\* NOTE \* Columns containing dates will not sort as expected because the [tinysort](https://github.com/Sjeiti/TinySort/issues/68) library does not support it natively.

## Screenshots

Markdown table

![github-sort-content-table](https://cloud.githubusercontent.com/assets/136959/16826529/99bc8b4a-4943-11e6-8c29-b53b2a02a461.gif)

Organization repos/people (only the current page)

![github-sort-content-organization](https://cloud.githubusercontent.com/assets/136959/16826910/11b08b44-4947-11e6-9fcd-2942df889c27.gif)

Following/You Know

![github-sort-content-following](https://cloud.githubusercontent.com/assets/136959/17037736/f2adc95c-4f57-11e6-8380-f20a5b38b827.gif)

## Change Log

### Verison 1.2.4 (12/13/2017)

* Add GM4 polyfill & update assets.
* Add sort to Your Teams.

### Version 1.2.3 (10/11/2017)

* Fix sort container selectors.

### Version 1.2.2 (10/8/2017)

* Update mutation script url.
* Fix linting issues.

### Version 1.2.1 (7/14/2017)

* Prevent duplicate header on browser back (Chrome).

### Version 1.2.0 (7/3/2017)

* Make repo file list sortable. Fixes [issue #24](https://github.com/Mottie/GitHub-userscripts/issues/24).

### Version 1.1.6 (5/16/2017)

* Change license to MIT.

### Version 1.1.5 (3/25/2017)

* Fix linting.

### Version 1.1.4 (1/13/2017)

* Remove extra css definitiion.

### Version 1.1.3 (1/11/2017)

* Clean up "closest" function.
* Update to match layout changes.

### Version 1.1.2 (12/31/2016)

* Remove unnecessary log.

### Version 1.1.1 (12/28/2016)

* Clean up linting issues.

### Version 1.1.0 (9/15/2016)

* Add sort to user navigation bar (Overview, Repositories, Stars, Followers & Following).

### Version 1.0.8 (9/12/2016)

* Beautified.

### Version 1.0.7 (9/3/2016)

* Add sort to [watching list](https://github.com/watching).

### Version 1.0.6 (9/2/2016)

* Clean up code & Fix sorting issue on main page repo boxes.

### Version 1.0.4 & 1.0.5 (8/20/2016)

* Include background no-repeat with sorted arrows. Fixes [issue #5](https://github.com/Mottie/GitHub-userscripts/issues/5).
* Update user repo tab class name. See [issue #5](https://github.com/Mottie/GitHub-userscripts/issues/5).

### Version 1.0.3 (7/29/2016)

* Prevent JS error when clicking on the TOC userscript arrows.

### Version 1.0.2 (7/21/2016)

* Add following/follower list sort.

### Version 1.0.1 (7/17/2016)

* Add missing !important flag & screenshot.

### Version 1.0.0 (7/13/2016)

* Initial commit.
