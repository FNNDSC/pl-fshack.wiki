Easiest way is to avoid Nvidia altogether.

First, you need to supplement the image with graphical libraries.

```bash
docker build -t fnndsc/pl-fshack:freeview - << DOCKERFILE
FROM fnndsc/pl-fshack:latest
RUN apt-get update -qq && apt-get install -qq \
    libglu1-mesa libxmu6 libglib2.0-0 qt5-default
ENTRYPOINT ["/usr/local/freesurfer/bin/freeview"]
DOCKERFILE
```

Edit this command before copying and pasting.

```bash
docker run --rm
  # connect to host computer's GUI
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY
  # run as normal user
  --env HOME --user $(id -u)
  # not strictly necessary but it'll save you from warnings
  --device /dev/dri
  # load your volume data
  -v $PWD/data.nii.gz:/data.nii.gz
  # docker image name and volume filename
  fnndsc/pl-fshack:freeview /data.nii.gz
```