A userscript that sorts comments by reaction

* The userscript adds a block of buttons under the first post.
  * The sort block is not visible when an issue has less than 2 reactions.
  * Clicking on a sort reaction button will sort the comments by the selected reaction: "+1", "-1", "laugh", "hooray", "confused" and "heart".
  * One extra button is included (speak no evil 🙊 monkey):
    * Clicking it will sort the comments using a calculated value based on all reactions for that comment.
    * The calculated values are as follows: "👍", "🎉" &amp; "❤️" = `+1`; "😄" = `+0.5`; "😕" = `-0.5`; "👎" = `-1`.
  * The first click applies a descending sort, the second an ascending sort and the third click restores the comment order.
  * Comments without a reaction and comments with the same (calculated) number of reactions will be added depending on its original order ([stable sort](https://en.wikipedia.org/wiki/Sorting_algorithm#Stability)).
* Progressively loaded comments:
  * The "load more comments" button will be moved to the top, immediately under the sort block. For easy access.
  * New comments are supposed to be included in the sort, but you may need to resort the column anyway. I'll troubleshoot the mutations script and fix this soon.
* Click [this link](https://raw.githubusercontent.com/Mottie/GitHub-userscripts/master/github-sort-reactions.user.js) to install from GitHub; or, install from [GreasyFork](https://greasyfork.org/en/scripts/38354-github-sort-reactions) or [OpenUserJS](https://openuserjs.org/scripts/Mottie/GitHub_Sort_Reactions).

## Screenshots

![sort-reaction-block](https://user-images.githubusercontent.com/136959/36068032-fa424a0e-0e90-11e8-8cf4-efb701bee3f9.png)

![github-sort-reactions](https://user-images.githubusercontent.com/136959/36067966-2affc1f0-0e8f-11e8-8bb7-991d3cd83827.gif)

## Change Log

### Version 0.1.0 (2018-02-10)

* Initial commit
