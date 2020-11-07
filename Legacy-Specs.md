A closer look at `Dockerfile`

**Why is `WORKDIR /usr/local/bin`**? The precedent is for a plugin to be run like


    docker run fnndsc/pl-appname appname /in /out

i.e., executable scripts are expected to be found in the working directory.
Runtime settings are implied by `Dockerfile`

    docker run --entrypoint /usr/bin/python --workdir /usr/local/bin fnndsc/pl-appname appname /in /out

Here, the file `/usr/local/bin/appname` was created by python *setuptools* during `pip install .`.
`--entrypoint /usr/bin/python` (also denoted by the class attribute `EXECSHELL` in the `ChrisApp`
subclass) is implied by the base image `fnndsc/ubuntu-python3`.
