# manifests: native Raspberry Pi 4

`rpi.xml` fetches the sources of a Yocto image for the Raspberry Pi 4 (64-bit), using Yocto 6.0 "wrynose" (LTS until
April 2030).

| Layer | Branch |
|---|---|
| bitbake | `2.18` |
| openembedded-core, meta-yocto, meta-openembedded, meta-raspberrypi | `wrynose` |
| [meta-custom-rpi](https://github.com/Chakib08/meta-custom-rpi) | `main` |

## Build container

Wrynose needs Python 3.9 and GCC 10.1 or later. Build the container from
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

```bash
source meta-custom-rpi/setup-environment
bitbake custom-rpi-image
```

The image is `tmp/deploy/images/raspberrypi4-64/custom-rpi-image-raspberrypi4-64.rootfs.wic.bz2`. To log in to the board, see
[meta-custom-rpi](https://github.com/Chakib08/meta-custom-rpi#ssh-access).
