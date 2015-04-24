When contributing to 18f.gsa.gov, we typically work on branches off of the main repo: not forks. What does this mean?

## If you work for 18F
(First, make sure you have the [laptop script installed](https://github.com/18F/laptop))

1. Open Terminal
1. Clone 18f.gsa.gov over ssh, run: `git clone git@github.com:18F/18f.gsa.gov.git` in your code directory. This will download the entire 18f.gsa.gov project.
1. If you're using a mac, run: `git config --global core.editor /usr/bin/vim`
1. Make a new branch, run `git checkout -b your-new-branch`
1. Flip over to your text editor (Sublime Text) and open the document you wish to edit. 
1. Make your changes!
1. When you're finished editing, flip back to Terminal and run: `git status` 
    you should see a screen that looks something like this:
    ```
    On branch secret-weapon-post
    Your branch is up-to-date with 'origin/secret-weapon-post'.
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git checkout -- <file>..." to discard changes in working directory)
    
          	modified:   _posts/2015-04-25-my-new-post.md
    
    no changes added to commit (use "git add" and/or "git commit -a")
    ```
    The line that starts "modified" in the middle should be the path to the file you edited.
1. Add it to your commit, run: `git add _posts/2015-04-25-my-new-post.md`
1. To complete the commit, run: `git commit`
    
    Now you're in an application called `vim`, a text editor kind of like Sublime, but it only works from the terminal. You might notice you can't type much in vim, and there's no obvious way to get out of it. Here are some quick tips, and see our "Beginner's guide to `vim` for more information.

    Type `I` to enter "insert mode" and then write your commit message. This should be a detailed and descriptive message about what you are changing. 

    Press `esc` to get out of insert mode.

    Type `:wq` to save and quit.
    
    After you commit you should see a message like this in the terminal:
    ```
    [your-branch b8f13be] the first line of your commit message
     1 file changed, xxx insertions(+), yy deletions(-)
    ```
    :tada: you did it! You committed your changes. Now they are saved for all of history.

1. Push your changes back to GitHub, run: `git push --set-upstream origin your-branch`. The `--set-upstream` part will tell git to remember to always push `your-branch` to GitHub's (`origin`) copy of `your-branch`. You only need to do this one time per branch. 

If you need to do more editing, your workflow looks like this from here on out:

1. Edit the file. Save it. 
1. `git add path/to/file.extn` (if you're not sure of the path, run `git status`)
1. `git commit`
1. `git push`

(If you are unsure if you have run a command correctly, use `git status` to check your work.)

You're done! If you go to https://github.com/18f/18f.gsa.gov and click on "Branches" you should find your branch in the list, you might even see a button to create a pull request. If you don't see one, go here: github.com/18f/18f.gsa.gov/pull/new, click the "compare" button and choose your branch from the list. Go ahead and do that now then drop a note in #18f-site or #blog and ask somebody to review it.

:tada: you made it through!