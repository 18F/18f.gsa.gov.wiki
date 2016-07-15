Pages of 18f.gsa.gov

* Standard error pages (keep but might need some designing)
  - 404.html
  - 500.html

* Directories
 - april-fools — archive of April Fools Day things we did at 18F, keep for posterity. Only catch is the 2016 one relies on some team profiles. Think about how we might replace them.
dashboard – 18f.gsa.gov/dashboard/ (Sunset, not moving with the site), will probably want to redirect /dashboard/ requests somewhere.
  - pif — We probably want to keep something that redirects 18f.gsa.gov/pif to pif.gov (Irony of this not currently working is not lost on me.)
  - press - Need to keep all of this, though the content needs some work.
  - project – All redirects to /dashboard
  - tags - All redirects for deprecated tags to somewhere else. Can probably scrap these but we should chat about it with content folks.

* Archives
  - feed.md - Probably want to keep this, redirects requests for /feed/ to /feed.xml Alternatively, figure out a way to make the jekyll-feed plugin accept both addresses.
  - index.html — This is the homepage
  - tags.html — This is the tag archive
  - team.html — This is /team/ we want to do _something_ about this but unclear what or how just yet.

* Pages
  - consulting.md - Cut
  - delivery.md – Cut
  - developer.md – Keep
  - developers.md – Keep
  - hire.md – Keep but replace eventually
  - humans.txt – Keep and update
  - join.md – Keep but replace eventually
  - linking-policy.md – Keep
  - robots.txt – Keep
  - thank-you.md – Keep (or change the post-submission action)
  - what-we-deliver-home.md – This is the homepage content for the "what we do" section
  - what-we-deliver.md - This is the page /what-we-deliver/