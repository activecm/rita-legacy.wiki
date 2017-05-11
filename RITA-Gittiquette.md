# RITA Gittiquette:
## Golden Rules:
- Do not split a single piece of work across multiple commits
  - Too many commits makes the git log unreadable
- Do not merge several pieces of work into a single commit
  - Fighting bugs is easier when code changes are logically grouped
- Do not edit the master or dev branches directly
  - The master and dev branches are the sole points of truth for Rita

## Silver Rules:
- Do not push feature branches to the main repository
  - Keeping the main repository clean and simple eases the user experience
- Do make sure your public commits leave the code in a working state
  - Fighting bugs is easier when each set of changes is testable
- Do rebase feature branches before submitting a merge request
  - Rebasing solves merge conflicts at the feature branch level
- Do merge branches with a merge commit (using --no-ff)
  - Merge commits create a paper trail and ease the reverting of features

## Bronze Rules:
- Do give your commits meaningful descriptions
  - Knowing what a commit changed without looking at the diff saves time
- Do not give your commits too verbose descriptions
  - Reading a description as long as a code diff takes time
- Do only branch features off of the dev branch
  - Branching features off of others complicates the git log and prevents rebasing
- Do not delete feature branches after they have been merged
  - Fighting bugs is easier when commit history is preserved

## Branching Model<sup>[3]</sup>:
- ocmdev/master
  - Holds the latest release of the code “Production”
- ocmdev/dev
  - Holds the latest integration of features “Staging”
- contributor/feature-description
  - Holds the changes developed to address a particular issue. Branched off of dev
- contributor/hotfix-issue-description
  - When a bug has been found in ocmdev/master, a hotfix branch is needed to patch it. Hotfix branches must start with “hotfix.”


## Working With Go<sup>[6]</sup>:
Since Go uses git for dependency management, developing on forked repositories can be difficult. However, once you know the trick it’s easy.
```
go get github.com/ocmdev/rita
cd src/github.com/ocmdev/rita
git remote add development [your git url]
```
Now, you can create local feature branches, make changes, and track them on your repository without changing the go import statements. Just remember to specify your remote when you push your changes.

## An Overview:
### Creating a feature<sup>[1][3]</sup>:
- Create an issue on the ocmdev/rita tracker
- Fork ocmdev/rita to your Github account
- Add your fork of Rita as a remote as shown above.
  - `git remote add development [your git url]`
- Checkout dev
  -  `git checkout dev`
- Create a feature branch to work on
  - `git branch [your new feature]`
- Checkout the new feature branch
  - `git checkout  [your new feature]`
- Work, commit, test, repeat
  - `git add [files]`
  - `git commit [short descriptive message]`
- Pull down the latest changes in dev
  - `git checkout dev`
  - `git pull origin dev`
- Checkout the feature branch 
  - `git checkout [your new feature]`
- Rebase the feature branch on dev<sup>[4]</sup>
  - `git rebase dev`
- Push your new commits to Github, remembering to specify your forked copy
  - `git push development [your new feature]`
- Open a merge request using Github’s interface
- Link to the opened issue
  - Example: This merge request addresses issue #34.

### Handling a merge request<sup>[5]</sup>:
- Read through the changes proposed and the linked issue
- Check for correctness
- Check for style
- Check if the feature branch is correctly based on the latest commit of dev
- Checkout the feature branch
  - `git remote add [other user’s name] https://github.com/[other user’s name]/rita.git`
  - `git fetch [other user’s name]`
  - `git checkout -b [other user’s name]/[feature branch name]`
- Run the code; test out the changes
- Respond with criticism if any on Github
- Repeat until the changes are acceptable
- Merge with merge commit (no-ff) 
  - Use the merge request process on Github or
    - `git checkout dev`
    - `git merge [feature branch name] --no-ff`
    - `git push origin dev`

### Handling a hotfix<sup>[3]</sup>:
- Ensure the hotfix branch fixes the issue
- Merge the hotfix branch into master with a merge commit (no-ff)
  - Use the merge request process on Github or
    - `git checkout master`
    - `git merge [hotfix branch name] --no-ff`
    - `git push origin master`
- Merge the hotfix branch into dev with a merge commit (no-ff)
  - Use the merge request process on Github or
    - `git checkout dev`
    - `git merge [hotfix branch name] --no-ff`
    - `git push origin dev`

## Recommended Reading:
1. [A great introduction to git.](http://rogerdudler.github.io/git-guide/)
2. [The git book describes the multi-repository model we have selected for Rita to a tee as an “Integration Manager Workflow.”](https://book.git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows)
3. [We use the branching model described here without the release branch.](http://nvie.com/posts/a-successful-git-branching-model/)
4. [Rebasing can be conceptually tricky. Atlassian provides a nice write up on the topic.](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
5. [When merging with Github, you are presented with several options. Github describes these options here.](https://help.github.com/articles/about-pull-request-merges/)
6. [A simple blog post explaining why we use remotes when dealing with git and go code.](http://blog.campoy.cat/2014/03/github-and-go-forking-pull-requests-and.html)
