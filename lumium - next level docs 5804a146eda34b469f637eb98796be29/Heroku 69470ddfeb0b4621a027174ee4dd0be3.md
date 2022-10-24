# Heroku

# Environments

On Heroku there are two pipelines, one for the frontend and one for the backend respectively. Both pipelines deploy source from the same monorepo, namely the repository below. Each pipeline defines two environments, one for staging and one for production. Each pipeline is also set up to use so called review-apps that get dynamically created and removed.

[https://github.com/d3psi/lumium](https://github.com/d3psi/lumium)

## Production

The production environment can and should be accessed on [https://lumium.space](https://lumium.space), but it is also reachable on [https://lumium-production-space.herokuapp.com](https://lumium-production-space.herokuapp.com/), however, full functionality can not be guaranteed. Redirects are in place which redirect a caller/user to the correct host.

## Staging

Similar to the production environment, staging can and should be accessed on [https://staging.lumium.space](https://staging.lumium.space), but it is also reachable on [https://lumium-staging-space.herokuapp.com](https://lumium-staging-space.herokuapp.com) once again, full functionality can not be guaranteed. Redirects are in place which redirect a caller/user to the correct host.

## Review Apps

Review apps are created by Heroku’s GitHub integration whenever a PR is created on GitHub. They correspond to temporary fully-featured environments purposed for testing changes before integrating them in the `develop` branch.

Review apps create a DNS entry using the Cloudflare API. They are accessible through either the host posted in the PR by the GitHub Integration or [https://pr-<number>.review.lumium.space](https://pr-<number>.review.lumium.space) (resp. [https://pr-<number>.api.review.lumium.space](https://pr-<number>.api.review.lumium.space) for the API).

Review apps have a completely detached setup, except for the authentication provider, which is the same as the staging environment. This is intentional, because otherwise you would have to go through the account creation and setup procedure every time you deploy a review app.

When a review app is created the contents of the staging database are copied to the review app’s database.

# Deployment

The staging and production environments on Heroku track the `develop` and `master` branches of the source repository respectively. Any push to one of these branches will result in an automatic deployment to the corresponding environment(s).

Any creation of a pull request and push thereof will result in a deployment to an automatically created review app on Heroku.

The hosts under which environments can be accessed are shown in PRs.