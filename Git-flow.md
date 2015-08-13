# How to Git It Done

1. make issue `go to issues on repo. click new issue. describe and predict commit messages`
2. checkout to dev branch `git checkout dev`
* branch out with issue #number `git checkout -b 1-remove-superfluous`
* blank push the branch `git push origin <branch>`
ticket should move from `to do` into `doing`
* go about your coding
* git add and commmit
* git pull origin dev, solve merge conflicts
* push branch `git push origin <branch>`
* on github, there should be a thing prompting you to make a pull request, do that, click files changed tab to check for mistakes
* On opening the pull request, type `Closes #issueNumber` into the comments box so that git and waffle know to move the issue from `doing` into `QA`
* let people know that you've made a pull request so they can QA. after they've QAed, they'll merge and delete the branch
* notify everyone to pull

## QAing
* run tests
* ionic serve --lab
* check files changed tab
* ionic emulate ios
* ionic uploadg, check ionic view app on phones

## When to merge to master
once we have 'versions', merge dev to master
