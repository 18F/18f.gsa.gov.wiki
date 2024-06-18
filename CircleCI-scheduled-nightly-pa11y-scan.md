In September of 2023 [an issue was created](https://github.com/18F/18f.gsa.gov/issues/3752) on the 18f.gsa.gov repo that reported that pa11y runs were too slow. The cause of the slowness was due to two factors: we ran a full scan regardless of what file(s) were changed and there were over a thousand URLs being checked. Those two factors led to pa11y scan times of ~25 minutes within CircleCI and since all pull requests had a build+scan executed with each change, this impacted developer and contributor experience significantly. Quite a bit of research was done about this issue and the solution consists of three main parts:

* A Jekyll (soon to be 11ty) [plugin](https://github.com/18F/18f.gsa.gov/blob/main/_plugins/pa11y.rb) that determines which files have been changed during a build and then outputs a list of those files to a file called `pa11y_targets`
* Steps in the [CircleCI config](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/.circleci/config.yml#L49) that use the `pa11y_targets` file list to do a scan if it's determined that a scan should be performed
* A scheduled full pa11y scan that runs "nightly" around 5am ET and works with the GitHub API and GitHub actions to create a GitHub issue with any errors

The first two parts of the solution led to ~4 minute pa11y scan times in most scenarios.

## Jekyll plugin

This plugin uses [Jekyll hooks](https://jekyllrb.com/docs/plugins/hooks/) (`:documents` and `:pages`) to determine what files have changed according to git. Changes to files within `assets/`, `_includes`, and `_sass` cause the plugin to sample 3 files (or less if there aren't 3 files to scan) from the blog, all [collections listed in the Jekyll config](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/_config.yml#L36), and 3 of the blog archive pages. Once the plugin determines what file(s) have changed and should be scanned it outputs those to a file named `pa11y_targets` which is used in the CI environment to let pa11y know what files should be scanned.

## CircleCI

Once the Jekyll build completes, a shell script is ran from the CircleCI config that checks for the existence of `pa11y_targets`. If the file is not found then the pa11y scan is skipped. If `pa11y_targets` exists then its contents are base64 encoded and pushed into an environment variable (`$PA11Y_TARGETS`) within CircleCI's `$BASH_ENV` area which lets some stateful information exist between job steps which are otherwise run "fresh". When it's time to run the pa11y scan, we base64 decode the contents of `$PA11Y_TARGETS` and pass that file list to pa11y. This is where the reduction in pa11y scan times on most pull requests comes from.

## Nightly pa11y scan

A full pa11y scan is performed against `main` every morning at 4:58am ET. The CircleCI config reads `pipeline.trigger_source` to know whether it should do a full scan or not. If `pipeline.trigger_source` is `schedule` then a full pa11y scan using the sitemap is ran which takes around 25 minutes as of June 2024. During the full scan, pa11y outputs the scanning of each url to stdout and if there are errors it outputs to stderr. A [`tee` command](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/.circleci/config.yml#L90) is used to cause the stderr output to be duplicated into a file named `pa11y-errors` for sending to GitHub. When pa11y exits without errors it will exit with a status code of 0 but if there are errors it will exit with a status code of 2, [that information is used](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/.circleci/config.yml#L91) to conditionally make a call to the GitHub API to report the pa11y errors.

## GitHub API

At the end of the nightly pa11y scan if errors are detected [a POST is made using cURL](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/.circleci/config.yml#L94) to `https://api.github.com/repos/18f/18f.gsa.gov/dispatches`. This POST sends a JSON body to GitHub, the JSON is formed using the `jq` utility and includes the base64 encoded contents of the `pa11y-errors` file in the `client_payload` key of the JSON. This POST causes a GitHub action that creates a new issue to be executed.

### GitHub API Authentication Token (Personal Access Token)
The [authentication token used](https://github.com/18F/18f.gsa.gov/blob/caley/nightly-pa11y-scan/.circleci/config.yml#L97) to call GitHub is stored as a [CircleCI environment variable](https://app.circleci.com/settings/project/github/18F/18f.gsa.gov/environment-variables) named `GITHUB_TOKEN`. This token is a [fine-grained personal access token](https://github.blog/2022-10-18-introducing-fine-grained-personal-access-tokens-for-github/) created by Caley Woods (caley.woods@gsa.gov) that has `contents:write` access granted just to the `18f/18f.gsa.gov` repository, the resource owner is the 18F organization but the token has no permissions to the 18F GitHub organization.

### Token compromise remediation
[tbd] The token can be deleted by the GitHub admins (needs verified)

## GitHub action

[The new issue GitHub action](https://github.com/18F/18f.gsa.gov/blob/main/.github/workflows/repository_dispatch_create_issue.yml) works on the `repository_dispatch` event which is started by the GitHub API call to the `/dispatches` endpoint mentioned above in the GitHub API step. The action receives the base64 encoded error output from pa11y, decodes it, and uses it to create a new GitHub issue with the pa11y error output in the issue body. 

## Miscellaneous

The other source of [`pipeline.trigger_source`](https://circleci.com/docs/pipeline-variables/#pipeline-values:~:text=pipeline.trigger_source) is `webhook` and those are events pushed to CircleCI from GitHub when commits to a branch with a pull request are made, this trigger causes the Jekyll changed files logic to be followed. 