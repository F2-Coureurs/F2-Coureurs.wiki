## Making changes
1. Create a feature branch in which to place your changes.
`git checkout -b [name-of-branch]`
2. Make your changes to the new branch.
3. Commit the changes to the branch. Make sure that the commit message is in the correct format. See below
`git commit -m [commit-message]`
4. Push your changes to a branch in your fork of the repository.
`git push origin master`
5. Submit a pull request to the repository in the F2 Coureurs organization.
6. Ask someone to merge your pull request. Best way is to send a link of the pull request in the Slack GitHub channel.

This process is explained in more detail [here](http://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/) and [here](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow). After the pull request is created, don't forget to update the Trello board.

**Note:** never push directly to upstream master

### General remarks
* Keep your commits small
* Create a branch when working on an item (`git checkout -b [name-of-branch]`)
* **Write tests for your solutions**
* Run all the tests to assure nothing else was accidentally broken

### Commit message format
Commit messages should follow the guidelines explained [here](http://chris.beams.io/posts/git-commit/).

Example: `[TASK ID] Create overview for the available drivers`.
Sometimes more explanation is needed. This can be described in the body of the commit message.

## Additional resources
* [About pull requests](https://help.github.com/articles/about-pull-requests/)
* [About collaborative development models](https://help.github.com/articles/about-collaborative-development-models/)
* [GitHub Help](https://help.github.com/)
* [What is version control](https://www.atlassian.com/git/tutorials/what-is-version-control)
* [Git tutorial](https://www.atlassian.com/git/tutorials/)

## Git commands
* [Git log command](https://www.atlassian.com/git/tutorials/git-log/summary)
* [Git cheat sheet](https://services.github.com/kit/downloads/github-git-cheat-sheet.pdf)
* [Git stash](https://www.atlassian.com/git/tutorials/git-stash)
* [Undoing changes](https://www.atlassian.com/git/tutorials/undoing-changes/git-checkout)