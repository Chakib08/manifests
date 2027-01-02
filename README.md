# manifests: Jetson Nano

`jetson-nano.xml` fetches the sources of a Yocto image for the NVIDIA Jetson Nano 4GB developer kit (P3450), using
[meta-tegra](https://github.com/OE4T/meta-tegra).

It uses Yocto 4.0 "kirkstone" with Jetson Linux R32.7.6 (JetPack 4.6.6, kernel 4.9). This is the last combination that
supports the original Jetson Nano: newer meta-tegra branches only support the Orin family, and NVIDIA has ended the R32 series.

| Layer | Branch |
|---|---|
| bitbake | `2.0` |
| openembedded-core, meta-yocto, meta-openembedded, meta-qt5 | `kirkstone` |
| meta-tegra | `kirkstone-l4t-r32.7.x` |
| [meta-custom-jetson](https://github.com/Chakib08/meta-custom-jetson) | `main` |

## Build container

Build the container from [dockerfiles](https://github.com/Chakib08/dockerfiles):

```bash
git clone https://github.com/Chakib08/dockerfiles
docker build -t yocto-build:ubuntu-22.04 -f dockerfiles/yocto-ubuntu-22.04.dockerfile dockerfiles

mkdir -p ~/jetson-dev
docker run -d --name jetson-env -v ~/jetson-dev:/home/linuxuser/jetson-dev yocto-build:ubuntu-22.04
docker exec jetson-env git config --global user.name "John Doe"
docker exec jetson-env git config --global user.email johndoe@example.com
```

If your user ID is not 1000, add `--build-arg UID=$(id -u)` to `docker build`.

## Fetch the sources

```bash
docker exec -it jetson-env bash
cd ~/jetson-dev
repo init -u https://github.com/Chakib08/manifests -m jetson-nano.xml -b jetson-nano-kirkstone
repo sync --no-clone-bundle --no-tags
```

## Build

```bash
source meta-custom-jetson/setup-environment
bitbake custom-jetson-image
```

The result is `tmp/deploy/images/jetson-nano-devkit/custom-jetson-image-jetson-nano-devkit.tegraflash.tar.gz`. To make an SD card
image from it and to log in to the board, see [meta-custom-jetson](https://github.com/Chakib08/meta-custom-jetson).
