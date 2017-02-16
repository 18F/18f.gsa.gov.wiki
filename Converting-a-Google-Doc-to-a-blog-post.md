The fastest way to convert a Google Doc is to use a command line tool called [Pandoc](http://pandoc.org/). While it does require using the Terminal, it's pretty easy to use if you follow these directions. If you don't have it installed, you should [install it now](http://pandoc.org/installing.html) — and don't worry about the extra instructions for PDF output.

1. First download the draft as a docx file. (In the Google Doc, click File > Download as… and choose "Microsoft Word (.docx)"
1. Create a new branch
1. Create a new post in `_posts` with a filename like `yyyy-mm-dd-slug-of-your-post-title.md`
1. Convert the post from docx to markdown with pandoc `pandoc -f docx -t markdown ~/Downloads/Title-of-the-downloaded-file.docx | pbcopy` (This will "copy" the markdown to your computer's clipboard).
1. Paste (cmd + v) the post into the post file
1. Download the images from the Google Doc
    1. Open the inspector (cmd + i)
    1. Click on the "Resources" tab
    1. In the left hand panel, click the arrow next to "Frames," then the arrow next to "(edit)" and then "Images."
    1. Find the photo you need. Right click on it and choose "Open image in new tab" on the image you want to download.
    1. In the new tab that opens, save the image (cmd + s) to `assets/blog/<slug-for-your-post>/<filename.jpg/png>` where `slug-for-your-post` reflects the title of your post and `filename` is a descriptive name of the image.
1. Open the post and [check for mistakes made in the conversion](https://github.com/18F/18f.gsa.gov/wiki/Troubleshooting-formatting-with-pandoc)
1. Make sure internal links are prefixed with `{{ site.baseurl }}`
1. Run `./serve` to build the site locally, open a browser at http://localhost:4000/site to preview it for yourself
1. Commit and push your branch to GitHub and you should see a preview at `https://federalist.fr.cloud.gov/preview/18f/18f.gsa.gov/<your-branch>` in a few minutes. `your-branch` is the same branch name you used when you created the branch

Alternative pandoc commands:
* `pandoc -f docx -t markdown ~/Downloads/Title-of-the-downloaded-file.docx > _posts/yyyy-mm-dd-slug-of-your-post-title.md` will convert the post and stick the resulting markdown into a new file (saves you the "paste" step above).
* Pandoc supports many input formats, if for some reason you don't have a docx, you might be able to still use pandoc to convert to markdown.
* You can create an alias in your Terminal so that you always get the pandoc command right. Open `~/.zshrc` and add this somewhere near the end. `alias pandocmd="pandoc -f docx -t markdown --atx-headers"`. Now when you need to convert a file, you type `pandocmd /path/to/draft.docx >> _/posts/yyyy-mm-dd-title-slug.md` and your terminal fills in the rest.


Shortcut flow (requires the alias above):

1. Download the Google Doc as a docx file
1. Pull new changes from `master` and create a new branch off of it
1. Open the docx file in Word or LibreOffice, copy the frontmatter from the docx and run `pbpaste > _posts/yyyy-mm-dd-title-slug.md`. Then save the docx and run pandoc.
1. Run `pandocmd /path/to/draft.docx >> _/posts/yyyy-mm-dd-title-slug.md`
1. Open the post in Atom and check for [conversion errors](https://github.com/18F/18f.gsa.gov/wiki/Troubleshooting-formatting-with-pandoc).
1. Download images from the Google Doc (See above)
1. Commit and push to publish to a Federalist preview

