This page describes how to format and publish a blog post on 18f.gsa.gov. It does not describe the editorial process, which can be found in the [blog drafts repository](https://github.com/18F/blog-drafts/) and assumes you have a post in Google Drive that is scheduled for publication.

This page also assumes:
* You have cloned the 18f.gsa.gov repository from GitHub
* You have Terminal open
* Your Terminal is in the same location as your 18f.gsa.gov clone. (On GitHub Desktop, you can right click on the repository name and choose "Open in Terminal" to get yourself in the right spot.)

If you're new to Git and GitHub, consider reading through the [18F how-to blog post about it](https://18f.gsa.gov/2015/03/03/how-to-use-github-and-the-terminal-a-guide/), taking Will Slack's GitHub class (watch for announcements about it or chat with Will), or reading [GitHub's guides](https://guides.github.com/activities/hello-world/).

## Step 0: Install Pandoc

Pandoc is a document conversion program. It can take input file formats like docx, and odt and turn them into other kinds of files like markdown, and html. If you don't have it already, [download pandoc here and run the installer `.pkg` file](https://github.com/jgm/pandoc/releases/tag/1.19.2.1) to add it to your computer. If you do have it, make sure you have version 1.19.2.1 or higher. (You can run `pandoc --version` in your Terminal app to find out what version you have.)

### Add a shortcut for Pandoc in your Terminal

The full command for converting an odt file to markdown is a bit long. To make that easier to remember, add an alias to your terminal.

* Run this command `echo "alias pandocmd=pandoc --atx-headers -f docx -t markdown_github" >> ~/.zshrc && source ~/.zshrc`

When you run that command, you won't see any confirmation that it worked. To check to see that it was successful, run `which pandocmd` and you should see the following output:

```
pandocmd: aliased to pandoc -f docx -t markdown_github --atx-headers
```

## Step 1: Reformat the links in Google Docs

To save yourself time later, reformat all the links in the Google Doc so that none of them are highlighted. You can do this by selecting all the text and hitting the "underline" button twice in the editor. After the first click, you'll see all the text underlined, then after the second click none of the text will be highlighted.

### What to watch out for at this step:

If, for some reason, the author decided to underline things other than links in the document, that formatting will be lost.

## Step 2: Download the post as a Microsoft Word (docx) file

Pandoc converts Google Docs best when they're downloaded as Microsoft Word files. You should be able to open the downloaded file on your Mac but you may want to [download a copy of LibreOffice](https://www.libreoffice.org/download/download/) or Microsoft Office for any final edits you may need to make. There are [instructions in the handbook for getting a copy of Microsoft Office](https://handbook.18f.gov/gsa-tools-equipment-and-transit/#get-a-copy-of-microsoft-office).

1. Open the blog post in Google Docs
1. Click "File" and hover your mouse over "Download As"
1. Choose "Microsoft Word (docx)"

### What to watch out for at this step:

The file will be downloaded in the default location according to your browser's settings.

## Step 3: Create a new branch on your 18f.gsa.gov clone

If you haven't "cloned" the 18F site repository yet, you should do that now. You can read GitHub's [documentation on how to clone a repo](https://help.github.com/articles/cloning-a-repository/) or [click this link to clone 18f.gsa.gov with GitHub Desktop](github-mac://openRepo/https://github.com/18F/18f.gsa.gov)

#### GitHub Desktop users

1. Switch to the `master` branch
1. Click the "sync" button
1. Click the "Add a branch" button
1. Give the branch a unique name and click the "Create branch" button

#### Terminal users

1. Run `git checkout master`
1. Run `git pull`
1. Run `git checkout -b new-blog-post`

### What to watch out for at this step:

You may get errors from Git at any of those steps. Most errors can be solved by running `git stash` but ask in the #git channel on Slack if you need help.

## Step 4: Copy the frontmatter into the markdown file

Follow all of these steps.

### In your word processor (Word or LibreOffice)

1. Open the docx of the blog post on your Mac
1. Select the frontmatter (all of it from the first `---` to the last `---`) and cut it (command+x)

### In your Terminal

1. Run `pbpaste > _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md` where `yyyy-mm-dd` is the publication date and `title-of-your-post-as-a-slug` is the post title in all lowercase with spaces and punctuation replaced by hyphens. For example, if today is April 24, 2017, and your post's title is "How to create blog posts at 18F" your filename will be: `2017-04-24-how-to-create-blog-posts-at-18f.md`.

### In your word processor
1. Save the blog post (docx) file and quit

Now you should have a new file with the name `yyyy-mm-dd-title-of-your-post-as-a-slug.md` in your `_posts` directory with the frontmatter you cut from the original file inside it. At the end, the original file should contain _only_ the text of the post.

## Step 5: Convert the blog post to markdown

1. Open the Finder and locate the downloaded docx file
1. Type `pandocmd ` (include the space at the end)
1. Drag the file from Finder into the Terminal window (this should add the path to the file)
1. Continue typing after the file name ` >> _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md` 
    
    This should result in a command that looks something like this: `pandocmd /Users/18F/Downloads/Filename.docx >> _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md`
1. Hit *return* (it will look like nothing happened, this is normal)
1. Run `atom .` to open the 18f.gsa.gov site in Atom
1. Find the blog post with the filename you gave in step 5 and open it

If all goes well, you should be looking at the markdown version of your blog post. To preview the content of the post type, `control + shift + M`. This will pull up your post in a preview pane beside the markdown.

### Things to watch out for at this step:

Make sure that the `yyyy-mm-dd-title-of-your-post-as-a-slug` part in this step is the same one you used in step 5.

## Step 6: Check for errors

Sometimes the blog post comes out perfectly but often there are small problems that happen in the conversion process. If people use **bold text** for section headings instead of Heading 1 or Heading 2, for example, you'll have to fix every section heading. Multi-line bulleted and numbered lists also often have problems. Here is a full list of problems you *might* encounter in your conversion. (PS: This is why you removed all the underlines from your links in step 1.)

## Step 7: Add images, blog components, and update post front matter 

There is an [example blog post](https://github.com/18F/18f.gsa.gov/blob/master/examples/blog-post.md) that contains examples of common patterns seen on blog posts, as well as required and optional front matter that populates a post.

More documentation is available in the [style guide](https://18f.gsa.gov/styleguide/blog/). 

## Step 8: Push your changes

Once you're ready to publish your changes, commit them to Git and push them to GitHub.

### GitHub Desktop users

### Terminal users

1. Run `git add _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md`
1. Run `git commit -m "First draft of a blog post"`
1. Run `git push origin new-blog-post`

In the first step, make sure `yyyy-mm-dd-title-of-your-post-as-a-slug.md` is the same as the file name you used in steps 4 and 5. In the second step, you can put whatever you want in between the `"` marks. In the final command, make sure `new-blog-post` is the same as the branch name you created in step 3.

### Things to watch out for at this step:

If the final `git push` command fails, ask for help in the #git channel on Slack. 