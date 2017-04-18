This page describes how to format and publish a blog post on 18f.gsa.gov. It does not describe the editorial process, which can be found in the [blog drafts repository](https://github.com/18F/blog-drafts/) and assumes you have a post in Google Drive that is scheduled for publication.

This page also assumes:
* You have cloned the 18f.gsa.gov repository from GitHub
* You have Terminal open
* Your Terminal is in the same location as your 18f.gsa.gov clone.

## Step 0: Install Pandoc

Pandoc is a document conversion program. It can take input file formats like docx, odt, and rtf and turn them into other kinds of files like markdown, html, and LaTeX. If you don't have it already, [download and install pandoc here](https://github.com/jgm/pandoc/releases/tag/1.19.2.1). If you do have it, make sure you have version 1.19.2.1 or higher. (You can run `pandoc --version` in your Terminal app to find out what version you have.)

## Step 1: Reformat the links in Google Docs

To save yourself time later, reformat all the links in the Google Doc so that none of them are highlighted. You can do this by selecting all the text and hitting the "underline" button twice in the editor.

### What to watch out for at this step:

If, for some reason, the author decided to underline things other than links in the document, that formatting will be lost.

## Step 2: Download the post as an "OpenDocument Format" file

Pandoc converts Google Docs best when they're downloaded as OpenDocument files. You should be able to open an ODT file on your Mac without any special program, but you can [download LibreOffice](https://www.libreoffice.org/) if you need to make any last minute edits to the source file.

1. Open the blog post in Google Docs
1. Click "File" and hover your mouse over "Download As"
1. Choose "OpenDocument Format (odt)"

### What to watch out for at this step:

The file will be downloaded in the default location according to your browser's settings.

## Step 3: Add a shortcut for Pandoc in your Terminal

The full Terminal command for converting an odt file to markdown is a bit long. To make that easier to remember, add an alias to your terminal.

1. Run this command `echo "alias pandocmd=pandoc --atx-headers -f odt -t markdown" >> ~/.zshrc`

### What to watch out for at this step:

Those commands should run without any trouble. If they don't, drop into the #18f-site channel for help.

## Step 4: Create a new branch on your 18f.gsa.gov clone

1. Run `git checkout master`
1. Run `git pull`
1. Run `git checkout -b new-blog-post`

### What to watch out for at this step:

You may get errors from Git at any of those steps. Most errors can be solved by running `git stash` but ask in the #git channel on Slack if you need help.

## Step 5: Copy the frontmatter into the markdown file

1. Open the blog post on your Mac
1. Select the frontmatter (all of it from the first `---` to the last `---`) and cut it (command+x) from the odt file
1. Run `pbpaste > _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md` where `yyyy-mm-dd` is the publication date and `title-of-your-post-as-a-slug` is the post title in all lowercase with spaces and punctuation replaced by hyphens.
1. Save the blog post (ODT) file.

This should create a new file with the name `yyyy-mm-dd-title-of-your-post-as-a-slug.md` in your `_posts` directory with the frontmatter you cut from the original file inside it. At the end, the original file should contain _only_ the text of the post.

## Step 6: Convert the blog post to markdown

1. Open the Finder and locate the downloaded ODT file
1. Type `pandocmd ` (include the space at the end)
1. Drag the file from Finder into the Terminal window (this should add the path to the file)
1. Continue typing after the file name ` >> _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md` 
    
    This should result in a command that looks something like this: `pandocmd ~/Downloads/Filename.odt >> _posts/yyyy-mm-dd-title-of-your-post-as-a-slug.md`
1. Hit *return* (it will look like nothing happened, this is normal)
1. Run `atom .` to open the 18f.gsa.gov site in Atom 
1. Find the blog post with the filename you gave in step 5 and open it

If all goes well, you should be looking at the markdown version of your blog post.

### Things to watch out for at this step:

Make sure that the `yyyy-mm-dd-title-of-your-post-as-a-slug` part in this step is the same as you used in step 5.

## Step 7: Check for errors

Sometimes the blog post comes out perfectly but often there are small problems that happen in the conversion process. If people use **bold text** for section headings instead of section headings, for example, you'll have to fix every section heading. Multi-line bulleted and numbered lists also often have problems. Here is a full list of problems you *might* encounter in your conversion. (PS: This is why you removed all the underlines from your links in step 1.)