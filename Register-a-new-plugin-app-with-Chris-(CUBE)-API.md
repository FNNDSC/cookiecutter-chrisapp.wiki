# Register a new plugin app in Chris

## Modify `./docker-make-chris_dev.sh` in the `ChRIS_ultron_backEnd` repo
Find the section in `./docker-make-chris_dev.sh` that contains `"Registering plugins..."`

## Register your new plugin by adding its docker image name to the array of plugins defined in that section of the script. For instance add the docker image name in a new line between doble quotes as shown here:
```bash
'declare -a plugins=("fnndsc/pl-simplefsapp"
                        "fnndsc/pl-simpledsapp"
                        "fnndsc/pl-pacsquery"
                        "fnndsc/pl-pacsretrieve"
                        "fnndsc/pl-med2img"
                        "fnndsc/pl-s3retrieve"
                        "fnndsc/pl-s3push"
                        "fnndsc/pl-dircopy"
                        "local/pl-geretrieve"
                        "local/pl-gepush"
                        )
```

## Run the `./docker-make-chris_dev.sh` script
This starts CUBE and all its services from the repository source directory with the new plugin already registered with the CUBE API.   