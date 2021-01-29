# Background

**Github Actions** provides continuous integration. It is more flexible than Dockerhub autobuilds, allowing buildx to be used for multi-platform images.

# Goals

Each time you push to Github, container images should be rebuilt and pushed to Dockerhub.

- platform support should include x86_64 and PowerPC
- `master` branch will be built as `:latest`
- tags and releases will be built as `:<tag>`

# Steps to enable

1. Add docker login credentials to https://github.com/FNNDSC/`{{ cookiecutter.app_repo_name }}`/settings/secrets/actions
2. Uncomment lines in `.github/actions/publish.yml`
