# manifests

## Configure git
```
# configure user name and email address
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
# configure git cookies. Needed for Gerrit to only contact the LDAP backend once.
git config --global http.cookieFile /tmp/gitcookie.txt
git config --global http.saveCookies true
```

## Setup your docker container
First, setup your docker container that will includes your workdir
```
# Create your workspace dir
mkdir -p rdkb-work

# Pull the docker image that includes all the x-compilation requirements
docker pull mohamedlaminek/yocto-rdk:1.0
docker run -it --name rdk-env --mount type=bind,source=$HOME/rdkb-work,target=/home/developer/rdkb-work mohamedlaminek/yocto-rdk:1.0

# If the container was stopped
docker start rdk-env
docker exec -it rdk-env bash

# To check all the running/stopped containers run
docker ps -a
```

## Setup RDK-B cross-compilation environment
Use repo to clone all the meta layers to build rdkb
```
cd rdkb-work/
repo init -u https://gitlab.com/meta1601722/manifests -m custom-rdkb.xml -b main
repo sync --no-clone-bundle --no-tags
```

Source and build the environment
```
MACHINE=raspberrypi4-rdk-broadband source meta-custom-rdkb/setup-environment
bitbake rdk-generic-broadband-image
```