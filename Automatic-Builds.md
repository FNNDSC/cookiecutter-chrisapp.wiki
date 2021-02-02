# Background

**Github Actions** provides _continuous integration_, which automatically tests your code whenever you make a commit.
If tests pass, your ChRIS plugin will be automatically uploaded to two places: **DockerHub** and the **ChRIS Store**.

**DockerHub** is a repository for container images. This is where the executables of your app live.

The **ChRIS Store** https://chrisstore.co is a second service which describes ChRIS plugins that live in DockerHub.

The developer's workflow looks like:

1. Write code.
2. `git push`
3. Create a Github release.

A chain of automatic steps execute on every push (and release) which builds and publishes your software.
Additionally, pull requests will be automatically built and tested but they will _not_ be published until they are merged.

# Goals

Each time you push to Github, container images should be rebuilt and pushed to Dockerhub.

- platform support should include x86_64 and PowerPC
- `master` branch will be built as `:latest`
- tags and releases will be built as `:<tag>`

# Steps to enable

During cookiecutter creation, answer "yes" (`1`) to `publish_from_github_actions`?


Your Github repository settings should define the following secrets. For help, see
https://docs.github.com/en/actions/reference/encrypted-secrets

name | value
-----|-------
`DOCKERHUB_USERNAME` | DockerHub username, e.g. "fnndscbot"
`DOCKERHUB_PASSWORD` | DockerHub password
`CHRIS_STORE_USER`   | https://chrisstore.co login in the form of `username:password` e.g. "chris:chris123"

# Extra Information

We choose Github Actions over competing platforms, e.g. DockerHub autobuilds and Travis CI.

The convenience of single-platform is unrivaled.
Moreover, true CI is more flexible than Dockerhub autobuilds, allowing buildx to be used for multi-platform images.