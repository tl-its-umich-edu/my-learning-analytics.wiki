The "Review/QA" lane should have the automation of "Done". The Done lane should not have any automation.

Issues closed will be moved into this column for Review/QA lane.

The current project board is https://github.com/tl-its-umich-edu/my-learning-analytics/projects/3

# Dev Workflow
* Issues should be closed when they are merged and re-opened only if they fail QA. 
* If you add a message in the first comment of a pull request like *Closes #332* *Fixes #332* it will close the issue when the PR is closed
* Issues should have a Milestone related to the next version
* Issues should have be put into a current project board

# QA Workflow
* Look at the current project board. 
  * Some issues need a developer to verify (or provide more information). Please use the label "dev review" to get developer attention
  * Move the card to the *Done* if it's verified
  * Move the card to the *In Progress* if it needs more work and this will re-open the issue.
