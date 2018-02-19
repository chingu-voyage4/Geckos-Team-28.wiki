## Waffle
### Labels
* **Index**- Any open issues automatically show up in this column.
* **Backlog**- The stories we know we need to do, but haven’t gotten to yet.
* **Next** - The stories we know need to be performed in the next Sprint. If we complete all the stories in the current sprint, we’ll go here to get more work before dipping into the backlog.
* **In Progress** - The stories that have to be completed in the current Sprint.
* **Blocked** - Stories that have been started, but can’t be completed due to an unfulfilled dependency on another story, or due to a decision that needs to be made, or a technical issue. These should be resolved as quickly as feasible so you don’t accumulate technical debt.
* **Reviewed** - Cards that need a review from team members.
* **Done** - Stories that have been completed. It’s important to move a story card to this lane only when the story is fully completed - coded, tested, and promoted to your release branch.

### Process
* add an issue, look at the number on the card (upper left corner - let's say it's `33` in this case)
* make a branch with a # and the number of the issue you're addressing at the end (eg. **example-branch-#33**) 
`git checkout -b example-branch-#33`
* push the branch to **origin** (this moves it to the **progress** card)
`git push --set-upstream-origin example-branch-#33`
* commit away
* add away
* push away
* when you're ready, issue a pull request at Github. Make sure to add `closes #33` in the description or title
* after review and after the PR is going to be closed, the card moves to **done**. (works only for merging into default branch). 

## Discord
* Text & audio meetings

## Meekan 
* Schedule meetings held on Discord

## Slack 
* Small talk
* Code sharing - _share lengthier code by creating code snippets_

## Google Hangouts 
* Screen sharing (debugging purposes)
	
## Google drive 
* Gathers member info docs, meeting docs, wireframes from draw.io.
	
## Draw.io set up
* Use for wireframes
* Save directly to Google Drive - _when you want to look at a wireframe, right click it and select “open with” and then “draw.io diagrams”_
