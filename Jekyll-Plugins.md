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

### Embeds

A single filter
[`embed`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/embeds.rb)
that takes a YouTube url like https://youtube-nocookie.com/blahblahblah and
spits out [the embed
HTML](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/embeds.rb#L6) at the correct dimensions. See it in action [on this blog post](https://github.com/18F/18f.gsa.gov/blob/c7a02f3798554fdaa1d7c7f109b5be1cb555b683/_posts/2014-12-12-going-to-gov-college.md#L31). We should consider replacing this with a plugin that fully implements oembed.

### Generate Data API

A [single
generator](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/generate_data_api.rb) that outputs the files in `_data` to an /api/ endpoint.
Not perfect and if we implement search with the
[`pages_api_search`](https://github.com/18F/jekyll_pages_api_search) plugin
we should deprecate this. It likely does not get much use as it is
currently written.

### Related posts

A template tag that links the current post to others with similar tags
or authors. Use it with `{% related_posts %} and optionally pass parameters
to format the list. By default it will print five posts in an unordered list. See it working [in the post layout](https://github.com/18F/18f.gsa.gov/blob/23db01d06f171d3bdbfa70c7e2635d6adf305f93/_layouts/post.html#L58).

#### Examples:

`{% related_posts %}` in a layout will print

```
<ul>
  <li><a href='#{@baseurl}#{post.url}'
class='related_posts'>"Title of the related post"</a></li>
</ul>
```

The `<li>` block will print once for each post returned.

- `{% related_posts | ol li %}` in a layout will print
```
<ol>
  <li><a href='#{@baseurl}#{post.url}'
class='related_posts'>"Title of the related post"</a></li>
</ol>
```

Like above, the `<li>` block will repeat for each post.

- `{% related_posts | span p %}` will print:
```
<span>
  <p><a href='#{@baseurl}#{post.url}'
class='related_posts'>"Title of the related post"</a></p>
</span>
```
The `<p>` block will repeat for each post

### Team

A single filter,
[`team_photo`](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/team.rb)
for returning a teammate's photo given a string with their photo's
filename. For example `{{ "boone" | team_photo }}` will look for a file at
`/assets/images/team/boone.jpg`. See it working on the [`headline`
include](https://github.com/18F/18f.gsa.gov/blob/c7a02f3798554fdaa1d7c7f109b5be1cb555b683/_includes/headline.html#L16),
[the /team/
page](https://github.com/18F/18f.gsa.gov/blob/1ec1540bc0fffb410e7d64f5e8a5588304a776f1/pages/team.html#L25)
and in several [posts where team members names and photos are
used](https://github.com/18F/18f.gsa.gov/blob/e4eabcbe98c609617d4459c7222d22d8a745df72/_posts/2016-03-21-we-asked-100-of-our-coworkers-why-did-you-join-18f.md#L62).

### Dashboard

A [generator that creates pages from a data
file](https://github.com/18F/18f.gsa.gov/blob/staging/_plugins/dashboard.rb)
at _data/projects.yml. Data from each project listed there is added to the
page object at generation time and available to [the dashboard
layout](https://github.com/18F/18f.gsa.gov/blob/staging/_layouts/dashboard.html).

## Jekyll Community

- 'jekyll-sitemap: Generates a sitemap for Google Webmaster Tools
- gem 'jekyll-archives': Auto-generates archives for posts by date, tag,
  and category
- 'jekyll-paginate': Creates an archive page for each set of _x_ posts.
- 'jekyll-redirect-from': Allows us to create redirects when renaming a
  post published with the incorrect name or date, or when changing the name
  of a popular page or tag.
- 'jekyll_frontmatter_tests': Allows us to define tests for each document
  type. (Technically we wrote this but it's a gem.)
- 'jekyll-feed': Creates a standard RSS feed for the blog.
- 'jekyll-seo-tag': Add metadata tags for search engines and social networks to better index and display your site's content.


