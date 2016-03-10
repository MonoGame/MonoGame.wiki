Welcome to the new world of Git. This revision control technology is a two-stage system where you maintain local copies of your repository, commit to those copies, and then push changes to a remote server. In the Git world, your remote is what we used to consider the server in CVS and SVN parlance. 

With Git, you will need to be familiar with your head revisions, branch names, and the concepts of forking repositories and then branching them. If this is your first time with any revision control system, welcome to the new world order. For you seasoned CVS and SVN experts, you will be doing more branching than you likely ever did with CVS and SVN. Just know that `cvs -j` is the equivalent of an upstream merge in Git.

### Tools and Nuances

You should use the Git shell or TortoiseGit for these operations because it is safer, l33t, and will expose more tools for you to more effectively manage the branching and merging (`git mergetool`) of your PRs. The Git client UI from GitHub is pretty, but if it finds an error, it will just complain and say "no."

See: [[http://code.google.com/p/tortoisegit/]]

In all likelihood your first commit was probably a full file change set (every line changed). There is a global setting for the _line ending fix up_ . You can use the Git client UI for managing your repo settings, as that tool is pretty nice for it. Fortunately, since you did your change on an isolated branch, you don't have to worry about this line ending fiasco mucking up the rest of your future work, and your reputation as an experienced developer.

### Forking Your Repository

You must first fork the mono/MonoGame repository. This will be your primary work horse from which you will request PR (pull requests) of the master team (those who can commit to the master head revision). You don't get to push to the master head unless you are anointed with the privilege from repo admin.

From the web site, I suggest you use the "Fork" link while you are at the **mono/MonoGame** home page. It will be quick. 

Next you will see your page change to " **myAccount/MonoGame** ". This is your new fork identifier. It's an ACTUAL repository that is a _copy_ of the upstream ( **mono/MonoGame** ) repository. Note that this fork is a zero-day operation, meaning that any changes to upstream are *not* automatically applied to your fork. You are now blazing your own trail and nobody can affect your work.

### Adding The Main Remote

If you intend to keep your fork up to date with the fast pace of the main repository, then you need to add a remote. This is done with a single command:

`git remote add upstream https://github.com/mono/MonoGame.git`

The repository URL is case sensitive, so if you mistype it, you will need to edit the `.git/config` file and correct the error. It will be obvious where your remote is referenced. You can't use Notepad to edit this file, so get a different plain text file editor that understands mixed line endings.

### Branching Your Repository

Now that you have a pristine fork of **mono/MonoGame**, you need to branch it. First, you make a working branch, which will be a scratch space you use to do dev work, experimental work, etc. This is where you bind your game for production release. You will never, ever, ever, do a PR from this branch.

`git checkout -b scratch`

See: [[http://www.kernel.org/pub/software/scm/git/docs/git-checkout.html]]

The checkout command takes `-b` as the branching command. The name you give your branch should be useful to yourself so you know that it is your scratch space for production use.

You can also work on your own main branch, but remember to set the New Branch option when you commit. This is where the Git GUI is nice. Using TortoiseGit you can set the new branch name during your commit and then push your changes back to the origin (your fork at GitHub) with the same branch name.

### Pull Requests and Issue Fixing

As you work you may find bugs or missing features in the source for MonoGame. When you do, log an issue for it. Then you create a branch from your pristine fork with a name like PR865 referering to the issue that you just logged (#865). 

`git checkout -b PR865`

Then from that branch, make your single, isolated, changes for issue 865, commit (git commit), and push to the remote (`git push`). Try to make your commit message descriptive if you can, it makes it easier for others to understand your change.

`git commit -m 'look what I did mom'`

See: [[http://www.kernel.org/pub/software/scm/git/docs/git-commit.html]]

`git push`

See: [[http://www.kernel.org/pub/software/scm/git/docs/git-push.html]]

After you have push'd your PR865, you need to get back on the github web site and issue a PR for your issue. There is a link "Pull Request" at the top of the screen. Click there, select your branch and select the target of your PR. This PR thing is a way for you to ask the admins to (1) review your changes, and (2) integrate them back into master. 

All done, so you can go back to work on your scratch branch and continue on with your awesome game. Eventually someone will pull your PR, integrate, and grant you 1 minute of fame as a contributor to MonoGame (high-five!).

### Changing your commit history

When tackling larger bugs you might make a number of commits to fix a particular problem. Some times it is desirable to "squash" those into one commit before submitting the PR. A more common occurrence is you get some feedback on your PR from the reviewer and you need to make some changes, which will add a new commit and you want to just have the single commit.

You can do this by using the "rebase -i" which is an interactive rebase. 

See: [[http://gitready.com/advanced/2009/02/10/squashing-commits-with-rebase.html]]

For example say you have 3 commits that you have done in your branch to fix an issue and you want to have just one commit for the whole thing. We'll say you are working on the 'PR865' example from the previous section. 

`git rebase -i HEAD~3`

First we do an interactive rebase using the '-i'. The 'HEAD~3' tells git that you want to deal with the last 3 commits including the HEAD. This command will put up a screen like this in the editor git is setup to use

```
pick 01d1124 look what I did mom
pick 6340aaa hacked it
pick ebfd367 initial commit

# Rebase 60709da..30e0ccb onto 60709da
#
# Commands:
#  p, pick = use commit
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#
# If you remove a line here THAT COMMIT WILL BE LOST.
# However, if you remove everything, the rebase will be aborted.
#
```

Reading the info you put 'squash' or 's' next to the commit you want to squash. Usually you leave the first one as pick and squash the rest. See the file and close it. Git will then as you to edit the commit message, it will concatenate all the commit messages into one and allow you to edit it. Once you are done save the file again and git will now rebase.

If all goes well a 'git log' will show your single commit at the top of the commit list.

Next step is to push your changes to your remote fork. If you have NOT pushed before you can use 

`git push origin PR865`

but if you did you will need to '--force' the push as git will need to rewrite the log history in the remote repo. You can you that with.

`git push --force origin PR865 `

Once that is done you can proceed with the PR as normal. If you already have a PR open that will be automatically updated.

### Updating Your Fork

When you are ready to update your fork with the latest revision, make sure that you have the remote added, as mentioned above:

`git remote add upstream https://github.com/mono/MonoGame.git`

Next, follow these steps:

`git fetch upstream`

`git rebase upstream/develop`

Fix any merge conflicts reported. Be mindful of this step because you don't want to commit conflicts into your local `HEAD`. Note that if you make changes to fix merge conflicts, then you will need to commit your changes to the local repository before you can push:

`git commit -a`

I suggest using `-a` so that all of the changes are pushed. You should again be mindful of this step just in case you want to use different merge notes for your conflict resolutions.

Next you need to push your local changes back to the github repository, called the 'origin'. You do this using the "git push" command, as in the following:

`git push origin develop`

The final push will set your origin's develop branch in sync with the main repository's develop branch. Once you are here, make sure that you update your working copies by dumping them in the trash and doing a fresh checkout of your `origin/develop` branch.

### In Case Of Emergency

Let's say you didn't follow the directions and you have some dangling commits on your repository that are getting in the way. If you want to remove commits, you must use the reset command:

`git reset --hard HEAD~1`

This will move your head *back* one commit (hence the ~1). If you want to go back 2 commits, then ~2 is the option to use. The pattern continues beyond 2 to as many commits as you want. This only affects your local copy. If you pushed your bad commits up to GitHub (they will show up on github.com), then you need to do the following as well:

`git push origin HEAD --force`

This will flush out the commits on GitHub for your repository and get you back on track to making clean commits and PRs.

### Summary

All of the commands that you will likely ever need in your journey to stardom, fame, and game development bliss, are the following:

 `git remote add upstream https://github.com/mono/MonoGame.git`

 `git fetch upstream`

 `git rebase upstream/develop`

 `git push origin develop`

 `git add [files changed]`

 `git commit -m "some keen and clever message"`

 `git push origin develop`

 `git reset --hard HEAD~1`

 `git push origin HEAD --force`

### References

[[http://stackoverflow.com/questions/1338728/how-to-delete-a-git-commit]]

[[http://cisight.com/tag/github-remove-upstream/]]

[[https://help.github.com/articles/fork-a-repo]]