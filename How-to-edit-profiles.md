As of June, 2015 each team member has a profile linked from 18f.gsa.gov/team/. To find your page, go there and find your name. If you can't find your name, it's probably because we haven't added your profile yet. We try to add profiles to the site as quickly as possible, but if you onboarded with a large class we might slow down a bit.

If you don't have a profile make sure you've followed the [instructions for adding yourself to the site](https://github.com/18f/18f.gsa.gov/#adding-yourself-to-the-site) on this repo's README. If you did all that send us a reminder in #18f-site.

Profiles on the team section have two parts to be concerned about: Some frontmatter and the body text. We've tried to keep the frontmatter as simple as possible, and this page will help you understand how they work together.

## Frontmatter
### The gist

The beginning of each profile looks like this:

```
---
name: boone
first_name: Greg
last_name: Boone
full_name: Greg Boone

role: Developer
team: Outreach

city: Washington
state: D.C.

github: gboone
twitter: gboone42
email: your.email@gsa.gov

project:
- 18f.gsa.gov
- Dashboard
- 18F EDU
---
```

These fields are required but editable:
```
name
first_name
last_name
full_name
```

These fields are required and not (usually) editable:
```
role
team
```

All other fields are optional but highly encouraged.

### The details
The frontmatter is basically a list of information about you that we use to fill in parts of the page. Let's take each piece one at a time:

#### Why four names?

Representing someone's name is [full of nuance](http://www.kalzumeus.com/2010/06/17/falsehoods-programmers-believe-about-names/) and we need flexibility to get it right for everybody. The closest we can get is this:

* `name`: Is a lowercase "slug," a short name that identifies you in urls. This name should be common across the hub and blog authors and we use it to match information in your profile on 18f.gsa.gov/team in those contexts.
* `first_name`: Recognizing that "first name" is a culturally relative term, this should be a name that represents how you are identified briefly _within the context of your own profile._ For example, on any given profile we'll list the person's blog posts and use `first_name` to fill in the heading. Feel free to change this at any time and our apologies in advane if we got it wrong.
* `last_name`: We probably should have called this "surname" (cultural relativity, again, we apologize). We use this field _only_ to sort the names on 18f.gsa.gov/team and nothing else. One catch here is that if your surname starts with a lowercase letter, please uppercase it to maintain alphabetical sorting. We do not use this value to _display_ your name. 
    
    (Technical details: sorting happens alphabetically first by upper case then lower case, so "von Wien" would get sorted after "Zimmerman" even though `v` comes before `z` in the alphabet. According to Ruby `Z` comes before `v`. This is the best workaround we have at the moment.)
* `full_name`: This might also be called "display name" which is however you want your name displayed canonically, in full, in the context of the site. We currently use this to generate the name that appears below your photo and in the headline at the top of your profile. You many change this at any time.

Be sure to put a space after the colon and put your name in quotations.

Example:

```
name: "tsnodgrass"
first_name: "Tamás"
last_name: "Snodgrass"
full_name: Tom Snodgrass
```

> Why not just mash `first_name` and `last_name` together? There are many reasons that all trace back to the article linked at the beinning of this section. Having these discrete fields allows us to respond flexibly to changes if we encounter a name we can't represent at some point in the future. Some people want to be known by their first initial and middle name. Some people will have spelling errors in their last name because of the sorting problem mentioned above. Your name is central to your identity. Please do not hesitate to get in touch if we can't appropriately represent your name on the page.

#### Role and team

Roles and teams are based on the latest organizational chart; our goal is for consistency and structure. We understand they can't fully capture everything you do at 18F but combined with the other information in your bio, the hope is that future team members, partners agencies, and our supporters will get a good picture. These are subject to change in the future, but the #18f-site team will take guidance from the org chart for these changes. 

We won't be accepting changes to your role and team unless they are factually incorrect.

#### City and State

Where are you? Be as specific or general as you wish here but we want this to represent the location of your office. If you live in Schaumberg, IL but commute to the Chicago office, we've listed you as Chicago. If you're not attached to an office, we're sensitive to your privacy. Feel free to leave this part blank if you like or list yourself by the nearest metro area, even if it's not where you live, for more ambiguity. A future iteration of the team page will likely sort team members by location. Please list a location but **only if you are comfortable doing so.**

List your city with the full name, no comma, and state with the postal code.

Example:

```
city: San Francisco
state: C.A.
```

#### GitHub and Twitter

We are currently linking to your GitHub and Twitter accounts _only if you explicity list them._ By listing them in your profile you are giving us permission to link to them on 18f.gsa.gov either now or in the future. Please list them without any `@` symbol.

Example:

```
twitter: xFake18Fpersonx
github: xFake18Fpersonx
```

#### Project

List as many or few projects as you are currently of at 18F. This can be products, guilds, workinggroups, or anything else! When you list projects be sure to use the same name they have in [the Dashboard](https://18f.gsa.gov/dashboard/). For example, instead of "OASIS" or "Discovery" list ["Discovery: OASIS Market Research Tool"](https://18f.gsa.gov/dashboard/project/discovery/). Put each project on a new line, begin with a hyphen, and put the name in quotations.

Example:

```
project:
- "Discovery: OASIS Market Research Tool"
- "Documentation Working Group"
- "18f.gsa.gov"
```

