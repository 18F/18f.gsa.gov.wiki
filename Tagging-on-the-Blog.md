Some guidelines for tagging on the blog.

## Formatting

- use all lower case tag names, even for proper nouns and acronyms (i.e. "18F" should be "18f", "GSA" should be "gsa"). We format them when we generate the site.
- *separate words with spaces* not dashes or underscores (**correct example:** "the hub", **incorrect examples:** "the-hub" or "the_hub")
- numbers are allowed
- list them like this:
    
    ```
    tags:
    - 18f
    - how we work
    - tagging
    ```

### Why is this important?

If you generate the site locally and look in the `_site/tags/` folder you might notice a few folders that look like they break these rules. There are a few reasons for that. 

When Jekyll generates the site it makes a folder and an `index.html` file inside it for each tag. When it does that it automatically substitutes all spaces with `-`. This is why it's important to always use spaces and not dashes. When Jekyll sees, for example, `how we work` on one post, it generates the `how-we-work` folder in your `_site/tags` directory. Then, if it sees `how-we-work` on a different post it overwrites the `how-we-work` folder it already created and you end up with an incomplete archive of only the posts tagged `how-we-work`. The same is true for capitalization.

All this means we need to be consistent and the formatting rules above are how we've decided to stay consistent.

### Redirections

When we first got this site started we used the same rules but didn't rely on [Jekyll's way of generating tag archives.](https://github.com/jekyll/jekyll-archives) We did it on our own and https://18f.gsa.gov/tags/how%20we%20work was the archive for the `how we work` tag. The catch was that https://18f.gsa.gov/tags/how-we-work was _also_ a page that was an archive for anything we didn't tag correctly. Other examples are `tags/18F events` and `tags/18F Consulting` which had counterparts at: `tags/18f events` and `tags/18f consulting`.

When we fixed that problem we also set up redirects for the older URLs to go to the right place. That's why you see both `how we work` and `how-we-work` folders in the `_site` directory. One (`how we work`) is the redirect pointing to the other (`how-we-work`). We do this to make sure people with bookmarks, other sites, and search engines all get to the right place. To see how we do it, check out [this pull request](https://github.com/18F/18f.gsa.gov/pull/921) which added the redirects and the [`jekyll-redirect-from` plugin](https://github.com/jekyll/jekyll-redirect-from) we use to make it happen.

With that in mind, please, use [the list below](#which-tags-to-use) and the [formatting rules above](#formatting) as your guide for tagging posts, _not_ the contents of your `_site/tags` folder.

## Which tags to use?
Try to use one of these:

- /developer
- 18f
- 18f consulting
- 18f events (depreciated, use "events")
- 1is2many
- api
- accessibility
- agile
- analytics
- anniversary
- bechdel test
- blog
- careeronestop
- code (depreciated, use "coding")
- coding
- content
- crowdwork
- culture
- dan brown (do not use)
- dap
- day in the life
- delivery
- demo
- demo day
- department of labor
- design
- developer
- devops
- digitalgov university
- discovery
- diversity
- eiti
- events
- fbopen
- fec
- federal acquisitions
- feedback
- foia
- github
- gov.uk
- gsa
- hackathons
- hacking bureaucracy
- hiring
- how we work
- howto
- hsts
- https
- interior
- interview
- jekyll
- join us
- kaitlin devine (do not use)
- lean
- longread
- market research
- midas
- modernization
- open data
- open government
- open source
- opengov
- our projects
- peace corps
- pif (depreciated, use "presidential innovation fellows")
- platform
- policy
- presentation
- presidential innovation fellows
- procurement
- products
- protosketching
- public service
- request for quote
- rfp ghostwriting
- search
- security
- services
- snippets
- speaker series
- success stories
- sunshine week
- team
- technical
- testing
- the hub
- training
- transparency
- tutorial
- twitter
- usability (deprecated, use "usability testing")
- usability testing
- usds
- useiti (depreciated, use "eiti")
- user experience
- user research
- user-centered design
- ux design
- what we learned
- workshop
- workshops (depreciated, use "workshop")
- yearone