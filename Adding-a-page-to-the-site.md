# Adding a page
Adding a page to the site requires a few steps and will vary depending on what kind of page it is and where you want it to appear in the site navigation.

## If it is a standalone page
1. Add a new markdown file to the `pages` directory/folder. Add the file extension `.md` to allow the site to interpret it as markdown.

Within that new markdown file, add [front matter](https://jekyllrb.com/docs/frontmatter/) with properties that dictate its display.

```yml
___
title: Some title
permalink: /link/where-your-page/lives/
layout: layout-name
___
``` 

For a list of potential layout names to use, [visit this directory for inspiration](https://github.com/18F/18f.gsa.gov/tree/master/_layouts).

Once your basic page is set up, you can add it to the proper navigation fields by including it in [navigation.yml](https://github.com/18F/18f.gsa.gov/tree/master_data/navigation.yml)

Add it to the list of "assigned" links and determine which navigation fields it will appear in.

```yml
text: Hire 18F
href: pages/hire.md
permalink: /hire/
in_menu: true
in_drawer: true
in_footer: true
```

You can also specify if the link has children to add subpaths beyond your file! To do this, specify a `children` property with an array of yml objects.

## If it is within a collection