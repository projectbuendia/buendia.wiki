First, we set up a droplet in Digital Ocean running Debian 9.7.

Then, log in as root and run the following:

### Create a buendia user and give it sudo access
```
adduser buendia
echo "buendia ALL=(ALL:ALL) NOPASSWD:ALL" > /etc/sudoers.d/10-buendia-user
cp -a .ssh ~buendia
chown -R buendia:buendia ~buendia
```

### Install buendia-server
```
apt-get update
apt-get install -y apt-transport-https
# Use buendia-github.list because buendia.list is overwritten by the buendia-* packages
echo "deb [trusted=yes] https://projectbuendia.github.io/builds/packages unstable main java" \
    >/etc/apt/sources.list.d/buendia-github.list
apt-get update
apt-get install -y buendia-server buendia-site-test
```