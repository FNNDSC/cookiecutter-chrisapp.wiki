# Python Environments

Virtual environments enable you to have different versions of the same package installed on the same system.

You need to specify a location for your environment (where packages are installed to). For example, `~/chrisenv`

There are three popular solutions, just pick one and stick with it:

- [venv](#venv)
- [virtualenv](#virtualenv)
- [conda](#conda)

Warning: if you are working on a machine at the FNNDSC, you might encounter [this bug](#long-shebangs-bug).

### venv

venv comes with Python 3, noting extra to install.

```bash
# set up, run once
python -m venv ~/chrisenv
# activate, run each time you open a shell
source ~/chrisenv/bin/activate
# (optional) deactivate, run after you're done working
deactivate
```

### virtualenv

#### Install virtualenv and virtualenvwrapper

```bash
pip install virtualenv virtualenvwrapper
```

#### Setup your virtual environments


Create a directory for your virtual environments e.g

    mkdir ~/python_envs


Open your .bashrc file

    vim ~/.bashrc


Add these two lines to your .bashrc file

    export WORKON_HOME=~/python_envs
    source $(which virtualenvwrapper.sh | head -n 1)


Create a new **Python3** virtual environment

    mkvirtualenv --python=python3 chrisapp_env

To activate chrisapp_env

    workon chrisapp_env

To deactivate chrisapp_env

    deactivate


### conda

Conda is general-purpose, it is not specific to Python.

https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html

note: [anaconda](https://anaconda.org/) users on macOS should use the conda environment tools
directly instead. See [this thread](https://stackoverflow.com/questions/42190984/dyld-library-not-loaded-error-preventing-virtualenv-from-loading) and the linked discussion on the
anaconda mailing list. A working set of commands is [noted here](https://github.com/FNNDSC/cookiecutter-chrisapp/pull/6#issuecomment-376626896).

## Long Shebangs (Bug)

`pip` changes the shebang (`#!/bin/python`) of scripts installed to the virtualenvironment.

When the virtualenvironment's `realpath` is unusually long, it will not work.
E.g. the FNNDSC LDAP mount point causes the shebang to be `#!/net/rc-fs-nfs/ifs/data/NoSync/FNNDSC-NR/neuro/labs/grantlab/users/my.name/my.virtualenvironment/bin/python`.

The error will be:

```
-bash: /net/rc-fs-nfs/ifs/data/NoSync/FNNDSC-NR/neuro/labs/grantlab/users/.../bin/python: bad interpreter: No such file or directory
```

https://stackoverflow.com/questions/10813538/shebang-line-limit-in-bash-and-linux-kernel

#### Fix

Replace the shebang with `#!/usr/bin/env python`.

```bash
sed -i '1 s/\/.*\//\/usr\/bin\/env /' file_to_patch.py
```

# Version Numbers

https://semver.org/

- Specify dependency versions in `requirements.txt`
- Specify version tag in `FROM` line of `Dockerfile`

# Style

Python code style and lint

- pylint
- flake8
- isort

# Dependencies

Python dependencies can be added to ``setup.py``.
After a successful build, track which dependencies you have installed by
generating the `requirements.txt` file.

```bash
docker run --rm local/{{ cookiecutter.app_repo_name }} -m pip freeze > requirements.txt
```

For the sake of reproducible builds, be sure that ``requirements.txt``
is up to date before you publish your code.

```bash
git add requirements.txt && git commit -m "Bump requirements.txt" && git push
```