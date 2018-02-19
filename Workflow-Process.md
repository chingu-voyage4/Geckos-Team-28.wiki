## Waffle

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