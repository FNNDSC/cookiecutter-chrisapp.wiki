Dockerhub can automatically build container images of your Github repositories on push. Although convenient, this is not the preferred solution because [only x86_64 builds are supported](https://github.com/docker/hub-feedback/issues/1779#issuecomment-478100972), and neither is a dark theme.

Recommended solution is to use Github Actions: https://github.com/FNNDSC/cookiecutter-chrisapp/wiki/Automatic-Builds

# Instructions

First, create a Docker Hub account on https://hub.docker.com/ if you don't already have one.

Once you log in, click the **Create Repository +**  button.

!["Create Repository +" button](https://user-images.githubusercontent.com/20404439/102689262-b8873500-41ca-11eb-8d38-2770df4c7afa.png)

Use the same as the Github repo. Then, click on the Github icon towards the bottom (it also should say "Connected" under the icon) and select your Github repository.

Keep the default rule which builds `master` branch as `:latest`.
Add a second rule which targets tags. It should look like the "Match versions" example: Source Type=Tag, Source=`/^[0-9.]+$/`. Docker Tag={sourceref}.

In this example, a Dockerhub autobuild is triggered for `fnndsc/pl-surfaces-fetus:1.0.2` when a git tag `1.0.2` is pushed to the Github repository https://github.com/FNNDSC/pl-surfaces-fetus

![image](https://user-images.githubusercontent.com/20404439/102689507-a8705500-41cc-11eb-9f4e-be496b8d04e1.png)

For more information on Automated Builds, please visit
https://docs.docker.com/docker-hub/builds/#configure-automated-build-settings

# Advanced

Use _continuous integration_ (CI) for specialized builds. For example, to create a [manifest list](https://docs.docker.com/registry/spec/manifest-v2-2/) to support multiple CPU architectures.

Automation servers provide CI:

- [Gitlab](https://about.gitlab.com/stages-devops-lifecycle/continuous-integration/)
- [Travis](https://travis-ci.org/)
- [Jenkins](https://www.jenkins.io/doc/)
- [Github Actions](https://github.com/features/actions) (new)

Most FNNDSC CI are hosted on [Travis](https://travis-ci.org/github/FNNDSC).

You can find an example on how to use Travis and Docker [buildx](https://docs.docker.com/buildx/working-with-buildx/) here: [fnndsc/ubuntu-python3/.travis.yml](https://github.com/FNNDSC/ubuntu-python3/blob/master/.travis.yml)

CAUTION: disable Dockerhub builds if using a different CI.