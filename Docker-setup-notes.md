## Installing Pootle on debian 9 (stretch) with docker

### Minimum hardware

Your (virtual) machine should have a minimum of **2GB available memory** to run the demo (1GB might be enough for small projects).
You will also need a minimum of **5GB available disk space** (excluding swap if in a vm).

### Install latest docker engine

following guide here https://docs.docker.com/install/linux/docker-ce/debian/

```
apt-get update
apt-get install \
     apt-transport-https \
     ca-certificates \
     curl \
     gnupg2 \
     software-properties-common
curl -fsSL https://download.docker.com/linux/debian/gpg | apt-key add -
add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/debian \
   $(lsb_release -cs) \
   stable"
apt-get update
apt-get install docker-ce

```

### Use the overlayfs2 storage driver (Optional - but better do it when setting up a server)

This will improve performance, reclaim diskspace properly, not be wierd like aufs, and generally make life easier. If you switch to this driver after install, you will have to dump/load or lose all your images

Add or edit your `/etc/docker/daemon.json` with the following:

```
{
    "storage-driver": "overlay2"
}
```
and then:

```
systemctl restart docker
```

### Install virtualenv

```
apt install git virtualenv
```

### Add a pootle group/user

```
useradd \
    -m \
    -d /home/pootle \
    -k /etc/skel \
    -s /bin/bash \
  pootle
```

### Add pootle to docker group

```
gpasswd -a pootle docker
```

### Create and activate the virtualenv

```
su pootle
mkdir ~/pootle_env
cd ~/pootle_env
virtualenv .
. bin/activate
```

### Clone the pootle repo

```
git clone https://github.com/translate/pootle
```

### Install host dependencies

```
cd pootle
pip install -r requirements/host.txt
```

### Run the Pootle demo!

```
makey demo
```
