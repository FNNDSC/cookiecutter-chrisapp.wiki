Autobuild after every push on Dockerhub.

TODO

# Advanced

Use _continuous integration_ (CI) for specialized builds. For example, to create a [manifest list](https://docs.docker.com/registry/spec/manifest-v2-2/) to support multiple CPU architectures.

Automation servers provide CI:

- [Gitlab](https://about.gitlab.com/stages-devops-lifecycle/continuous-integration/)
- [Travis](https://travis-ci.org/)
- [Jenkins](https://www.jenkins.io/doc/)
- [Github Actions](https://github.com/features/actions) (new)

Most FNNDSC CI are hosted on [Travis](https://travis-ci.org/github/FNNDSC).