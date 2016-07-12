The 18F site has a mix of [plugins we wrote](https://github.com/18F/18f.gsa.gov/tree/staging/_plugins), and plugins [written by the Jekyll community](https://github.com/18F/18f.gsa.gov/blob/staging/Gemfile#L8-L16). This page describes what they're for and explains how to use them.

## We wrote

All the plugins we wrote are ruby files in the [`_plugins` directory](https://github.com/18F/18f.gsa.gov/tree/staging/_plugins) in the 18f.gsa.gov repo.

### [author](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb)

The author file contains several [Liquid filters](https://jekyllrb.com/docs/plugins/#liquid-filters) and a [two template tags](https://jekyllrb.com/docs/plugins/#tags). The liquid filters manipulate a string within a layout, include, or even a Jekyll document. You use them with a pipe after the string, and the filter after the pipe. For example: `{{ "STRING" | downcase }} will print "string" in the template. Template tags trigger a command to output something to the page. They usually look like this: `{% command %}` 

#### Filters

- [`lookup`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb#L71-L96): Looks the string up in a specified data file and returns a specific key. For example: `{{ "boone" | lookup:"authors,full_name" }}` will look for `boone` in [`authors`](https://github.com/18F/18f.gsa.gov/blob/staging/_data/authors.yml) and return [`full_name`](https://github.com/18F/18f.gsa.gov/blob/staging/_data/authors.yml#L133).
- [`team_link`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb#L98-L115): Looks for either a team member or author matching the string and returns their full_name wrapped in a link to their team page or other URL. For example: `{{ "boone" | team_link }}` will look for [a teammate](https://github.com/18F/18f.gsa.gov/tree/staging/_team) named "boone" and, if found, will return a link to [their profile page](18f.gsa.gov/team/boone). If a teammate can't be found, the plugin looks for an [author](https://github.com/18F/18f.gsa.gov/blob/staging/_data/authors.yml) and uses the `url` if listed. For example: {{ "deniseturnerroth" | team_link }}` will find the matching author and [link to her listed url](https://github.com/18F/18f.gsa.gov/blob/staging/_data/authors.yml#L280).
- [`with_pic`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb#L60-L70): Looks for an image in `/assets/images/team` matching the specified string and prints an `img` tag. For example, `{{ "boone" | with_pic }}` returns: `"<img class='img-circle team-img bio-clip' src='/assets/images/team/boone.jpg' alt='18F team member Greg Boone'>"`

#### Template tags

- [`authored_posts`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb#L30-L57): Finds all posts authored by the individual whose name is assigned to the page. It is designed for use with the team pages. See the source for [Aaron Snow's](https://github.com/18F/18f.gsa.gov/blob/staging/_team/aaron.md) for an example of how the frontmatter should be structured. You must also pass a value to the variable `heading` with a pipe. Example: `{% authored_posts | heading=h3 %}` will list the posts for the current author under an `h3` heading. See it in use on the [`sidebar` include](https://github.com/18F/18f.gsa.gov/blob/staging/_includes/sidebar.html#L15).
- [`author`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/author.rb#L2-L28): Returns an author's `full_name` wrapped in a `span` tag. This is not currently in use in any templates or includes.