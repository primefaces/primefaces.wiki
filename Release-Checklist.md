# Release a new major version

...
- After the release, we need to create a new branch for the STS version
  e.g. if master is now `17.0.0-SNAPSHOT`, we need to create a branch `16.X` from the latest `16.0.0` tag.
- create a new app on digital ocean for the version 16 show and adjust the 
- now adjust the showcase deployment in the branch in: github/workflows/deploy-showcase.yml to change the `app_name` to primefaces16-showcase

...


# Release a new minor version