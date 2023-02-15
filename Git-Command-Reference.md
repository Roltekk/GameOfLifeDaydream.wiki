## General Git reference:
https://www.atlassian.com/git/

## Branching
[Reference (atlassian)](https://www.atlassian.com/git/tutorials/using-branches)

List all of the branches in your repository (just for informational purposes).

`$ git branch`

Create a new branch called \<branch\> (name it whatever you want). This does not check out the new branch:

`$ git branch <branch>`

Checkout the new branch called \<branch>\:

`$ git checkout <branch>`

Commit changes to the new branch and push to origin:

`$ git add -A` (or add manually whatever changes you wish)

`$ git commit -m "any message to describe commit"`

`$ git push origin <branch name>`

---
## Workflow to when ready to commit

Temporarily stores your change:

`$ git stash`

Pull from the remote branch any new changes from other people:

`$ git pull --rebase origin <branch name>`

Reapply the changes you have made:

`$ git stash pop`

Once this is done, clean up any conflicts that you find

Continue with adding the files you wish to change:

`$ git add -A` (careful not to add all if it is not desired)

`$ git commit -m "any message to describe commit"`

`$ git push origin <branch name>`

---
## Removing git tracked files that should be ignored
Sometimes when adding files to be commited, temporary files (possibly created during builds or other reasons) become added that we do not want to track in the repository.  Sometimes those files get committed before a user can add them to the .gitignore file.

In order to update the .gitignore file, these methods have been successful:

* To untrack a single file that has already been added/initialized to your repository, i.e., stop tracking the file but not delete it from your system use:

`$ git rm --cached `*`<filename>`*

* To untrack every file that is now in your .gitignore:

<p>
1. ***First commit any outstanding code changes***, and then run this command:

`$ git rm -r --cached .`
<p>
2. This removes any changed files from the index(staging area). then just run:

`$ git add .`
<p>
3. Commit it:

`$ git commit -m ".gitignore is now working"`

---
## Handy Helpers

Store your entered login and password for an hour (change timeout as desired)

`$ git config --global credential.helper "cache --timeout=3600"`

Make aliases for quicker/easier commandline execution of common tasks

```
git config --global alias.co checkout
git config --global alias.ada 'add -A'
git config --global alias.ci commit -m
git config --global alias.st status
git config --global alias.br branch
git config --global alias.hist 'log --pretty=format:"%h %ad | %s%d [%an]" --graph --date=short'
git config --global alias.type 'cat-file -t'
git config --global alias.dump 'cat-file -p'
git config --global alias.fall 'fetch --all'
git config --global alias.rehe 'reset --hard HEAD'
git config --global alias.subre 'submodule update --recursive --remote'

```
etc.

List all current aliases

`$ git config --get-regexp '^alias\.'`

Removing an alias
`$ git config --global --unset <alias.something>`

Ignore file permission changes:

`$ git config core.fileMode false`

---
## Keeping clean

Remove all your local branches which are remotely deleted:

`$ git fetch -p`

If you are on git 1.8.5+ you can set this automatically:

`$ git config fetch.prune true`

or

`$ git config --global fetch.prune true`

Prune loose objects older than date:

`$ git gc --prune=now`

---
## Managing single files

You can force a checkout of a single file (clearing any changes) using by this command:

`$ git checkout -- <file>`

Note: the '--' is not required, but will to disambiguate branch names from filenames 

Checking out a particular version of a file:
```
git checkout v1.2.3 -- file         # tag v1.2.3
git checkout stable -- file         # stable branch
git checkout origin/master -- file  # upstream master
git checkout HEAD -- file           # the version from the most recent commit
git checkout HEAD^ -- file          # the version before the most recent commit
```
---