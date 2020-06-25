THIS PAGE IS OBSOLETE. Using nvidia-container-toolkit, there is no need to build the docker images from a base image containing Nvidia blobs.

# Motivation

Nvidia compatibility is best handled by using base images provided by Nvidia which come pre-installed with the correct drivers.

# Prerequisites

[nvidia-container-toolkit](https://github.com/NVIDIA/nvidia-docker#nvidia-container-toolkit) should be installed correctly on host machine.

Verify:

```bash
nvidia-container-cli info
docker run --gpus all nvidia/cuda:10.0-base nvidia-smi
```

# Build

Basically, we're copying everything over from our desired image to [nvidia/opengl:1.0-glvnd-runtime-ubuntu18.04](https://hub.docker.com/r/nvidia/opengl)

```bash
docker build -t fnndsc/pl-fshack:nvidia - << DOCKERFILE
FROM nvidia/opengl:1.0-glvnd-runtime-ubuntu18.04
RUN apt-get update -qq && apt-get install -qq libglu1-mesa libxmu6 libglib2.0-0 qt4-default libgomp1
ENV PATH="/usr/local/freesurfer/bin:/usr/local/freesurfer/fsfast/bin:/usr/local/freesurfer/tktools:/usr/local/freesurfer/mni/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:" \
    FREESURFER_HOME="/usr/local/freesurfer" \
    SUBJECTS_DIR="/outgoing" \
    MINC_LIB_DIR="/usr/local/freesurfer/mni/lib" \
    MNI_DATAPATH="/usr/local/freesurfer/mni/data" \
    PERL5LIB="/usr/local/freesurfer/mni/share/perl5" \
    MINC_BIN_DIR="/usr/local/freesurfer/mni/bin" \
    MNI_PERL5LIB="/usr/local/freesurfer/mni/share/perl5" \
    FMRI_ANALYSIS_DIR="/usr/local/freesurfer/fsfast" \
    FUNCTIONALS_DIR="/usr/local/freesurfer/sessions" \
    LOCAL_DIR="/usr/local/freesurfer/local" \
    FSFAST_HOME="/usr/local/freesurfer/fsfast" \
    MNI_DIR="/usr/local/freesurfer/mni" \
    FSF_OUTPUT_FORMAT="nii.gz"
COPY --from=fnndsc/pl-fshack /usr/local/freesurfer/ /usr/local/freesurfer/
ENTRYPOINT ["/bin/bash"]
```

# Run

Start an interactive shell inside a container.

Edit the code below before copying and pasting.

```
docker run --rm 
  # connect to host computer's GUI
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY
  # run as normal user
  --env HOME --user $(id -u)
  # GPU stuff
  --gpus all --device /dev/dri
  # need these variables for PRIME (laptop with hybrid graphics)
  -e __NV_PRIME_RENDER_OFFLOAD -e __VK_LAYER_NV_optimus -e __GLX_VENDOR_LIBRARY_NAME
  # load your brain data
  -v $PWD/someones_epi.nii.gz:/data.nii.gz
  # interactive shell
  -it --entrypoint /bin/bash
  # docker image name
  fnndsc/pl-fshack:nvidia
```

Inside the container shell you can run

```bash
freeview /data.nii.gz
```

Confirm that the GPU is in use by running `nvidia-smi` on the host.

## Result

![freeview_nvidia_container](https://user-images.githubusercontent.com/20404439/85347239-0a722b00-b4c6-11ea-88bd-1f3e45d2c5cc.png)

# Why Not Freeview Entrypoint?

Let's try calling `freeview` directly...

```bash
docker run --rm  \                 
  [...]          \
  --entrypoint /usr/local/freesurfer/bin/freeview fnndsc/pl-fshack:nvidia
```

Sometimes it works, sometimes it doesn't. Seems like a race condition in MPI. **This is an upstream bug.**

```
error: No such file or directory
[0]PETSC ERROR: ------------------------------------------------------------------------
[0]PETSC ERROR: Caught signal
[0]PETSC ERROR: Try option -start_in_debugger or -on_error_attach_debugger
[0]PETSC ERROR: or see http://www.mcs.anl.gov/petsc/petsc-as/documentation/troubleshooting.html#Signal[0]PETSC ERROR: or try http://valgrind.org on linux or man libgmalloc on Apple to find memory corruption errors
[0]PETSC ERROR: configure using --with-debugging=yes, recompile, link, and run 
[0]PETSC ERROR: to get more information on the crash.
[0]PETSC ERROR: --------------------- Error Message ------------------------------------
[0]PETSC ERROR: Signal received!
[0]PETSC ERROR: ------------------------------------------------------------------------
[0]PETSC ERROR: Petsc Release Version 2.3.3, Patch 13, Thu May 15 17:29:26 CDT 2008 HG revision: 4466c6289a0922df26e20626fd4a0b4dd03c8124
[0]PETSC ERROR: See docs/changes/index.html for recent updates.
[0]PETSC ERROR: See docs/faq.html for hints about trouble shooting.
[0]PETSC ERROR: See docs/index.html for manual pages.
[0]PETSC ERROR: ------------------------------------------------------------------------
[0]PETSC ERROR: Unknown Name on a linux-gnu named 55d7ff0224c8 by Unknown Tue Jun 23 00:25:47 2020
[0]PETSC ERROR: Libraries linked from /autofs/space/lyon_006/pubsw/Linux2-2.3-x86_64/packages/petsc/2.3.3-p13/src/petsc-2.3.3-p13/lib/linux-gnu-c-opt
[0]PETSC ERROR: Configure run at Tue Aug 10 15:01:59 2010
[0]PETSC ERROR: Configure options --with-debugging=no --with-cc=gcc --with-fc=g77 --download-f-blas-lapack=0 --download-mpich=1 --with-mpi=1 --with-x=0 --with-gnu-copyright-code=0 --with-shared=0 COPTFLAGS=-O3 CXXOPTFLAGS=-O3 FOPTFLAGS=-O3
[0]PETSC ERROR: ------------------------------------------------------------------------
[0]PETSC ERROR: User provided function() line 0 in unknown directory unknown file
[unset]: aborting job:
application called MPI_Abort(MPI_COMM_WORLD, 59) - process 0
```

For whatever reason, the `freeview` command _must_ be read in from STDIN.

The following will (sometimes) _not_ work:

```bash
docker run --rm  \
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY \
  --env HOME --user $(id -u) \
  -v $PWD/someones_epi.nii.gz:/data.nii.gz \
  --gpus all --device /dev/dri \
  --entrypoint /usr/local/freesurfer/bin/freeview fnndsc/pl-fshack:nvidia /data.nii.gz

docker run --rm  \
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY \
  --env HOME --user $(id -u) \
  --gpus all --device /dev/dri \
  --entrypoint /usr/local/freesurfer/bin/freeview fnndsc/pl-fshack:nvidia

docker run --rm  \
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY \
  --env HOME --user $(id -u) \
  --gpus all --device /dev/dri \
  -it --entrypoint /bin/bash fnndsc/pl-fshack:nvidia -c freeview
```

I found that using `docker run -i` and a herestring instead works 100% of the time.

```
docker run --rm  \
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY \
  --env HOME --user $(id -u) \
  --gpus all --device /dev/dri \
  -i --entrypoint /bin/bash fnndsc/pl-fshack:nvidia <<< freeview

docker run --rm  \
  -v $HOME/.Xauthority:$HOME/.Xauthority -v /tmp/.X11-unix:/tmp/.X11-unix -e DISPLAY \
  --env HOME --user $(id -u) \
  -v $PWD/someones_epi.nii.gz:/data.nii.gz \
  --gpus all --device /dev/dri \
  -i --entrypoint /bin/bash fnndsc/pl-fshack:nvidia <<< "freeview /data.nii.gz"
```

