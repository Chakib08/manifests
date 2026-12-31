# manifests: native Raspberry Pi 4

This branch builds a plain Yocto image for the Raspberry Pi 4 (64-bit), without RDK, using Yocto 6.0 "wrynose"
(LTS until April 2030). It only uses `rpi.xml`; the other manifests belong to the RDK builds, see the
[main branch](https://github.com/Chakib08/manifests/tree/main).

| Layer | Branch |
|---|---|
| bitbake | `2.18` |
| openembedded-core, meta-yocto, meta-openembedded, meta-raspberrypi | `wrynose` |
| [meta-custom-rpi](https://github.com/Chakib08/meta-custom-rpi) | `main` |

## Build container

Wrynose needs Python 3.9 and GCC 10.1 or later, so the RDK-B container (Ubuntu 20.04) cannot build it. Build this one from
[dockerfiles](https://github.com/Chakib08/dockerfiles):

```bash
git clone https://github.com/Chakib08/dockerfiles
docker build -t yocto-build:ubuntu-24.04 -f dockerfiles/yocto-ubuntu-24.04.dockerfile dockerfiles

mkdir -p ~/rpi-dev
docker run -d --name yocto-env -v ~/rpi-dev:/home/linuxuser/rpi-dev yocto-build:ubuntu-24.04
docker exec yocto-env git config --global user.name "John Doe"
docker exec yocto-env git config --global user.email johndoe@example.com
```

If your user ID is not 1000, add `--build-arg UID=$(id -u)` to `docker build`.

## Fetch the sources

```bash
docker exec -it yocto-env bash
cd ~/rpi-dev
repo init -u https://github.com/Chakib08/manifests -m rpi.xml -b rpi-wrynose
repo sync --no-clone-bundle --no-tags
```

## Build

Put the SSH public keys that may log in to the board in `~/rpi-dev/authorized_keys` first: the image has no password login.

```bash
source meta-custom-rpi/setup-environment
bitbake custom-rpi-image
```

The image is `tmp/deploy/images/raspberrypi4-64/custom-rpi-image-raspberrypi4-64.rootfs.wic.bz2`.
