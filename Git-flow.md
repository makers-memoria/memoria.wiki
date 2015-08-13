1) make issue `go to issues on repo. click new issue. describe and predict commit messages`
2) checkout to dev branch `git checkout dev`
3) branch out with issue #number `git checkout -b 1-remove-superfluous`
4) blank push the branch `git push origin <branch>`
ticket should move from backlog
5) go about your coding
6) git add and commmit
7) git pull origin dev, solve merge conflicts
8) push branch `git push origin <branch>`
9) on github, there should be a thing prompting you to make a pull request, do that, click files changed tab to check for mistakes
10) let people know that you've made a pull request so they can QA. after they've QAed, they'll merge and delete the branch
11) notify everyone to pull

QAing) run tests, check ionic serve --lab, files changed thing, emulator, ionic view app test

once we have 'versions', merge dev to master