From scratch:

```bash
# setup vm
pacman -S lxd
usermod -a -G lxd caleb
systemctl enable --now lxd
lxd init

# Setup bash shell env for builds & pushes
cat <<- EOF >> ~/.bashrc
export DEBFULLNAME="Caleb Maclennan"
export DEBEMAIL="caleb@alerque.com"
export QUILT_PATCHES=debian/patches
eval \$(gpg-agent)
eval \$(ssh-agent)
EOF

# map a host user to the home directory so we have GPG keys and a stable build dir
lxc launch images:ubuntu/groovy sile-groovy -c security.privileged=true
lxc config device add sile-groovy home disk source=$HOME path=/home/ubuntu
printf "uid $(id -u) 1000\ngid $(id -g) 1000" | lxc config set sile-groovy raw.idmap -

# install build tools
lxc exec sile-groovy -- apt-get install -y gpg curl wget bzr devscripts equivs software-properties-common

# add own PPA for deps
lxc exec sile-groovy -- add-apt-repository ppa:sile-typesetter/sile

# make it easier for GPG to get passphrase from nested container + shell
echo "pinentry-mode loopback" >> ~/.gnupg/gpg.conf

# login to launchpad
bzr launchpad-login alerque

# Make sure bzr knows who we are
bzr whoami "Caleb Maclennan <caleb@alerque.com>"
```

From previous:
```bash
# enter vm
lxc exec sile-groovy -- su ubuntu -l

# get & extract source of the thing you'll build
curl -fsSL https://github.com/sile-typesetter/sile/releases/download/v0.10.15/sile-0.10.15.tar.xz -o sile_0.10.15.orig.tar.xz

# extract and enter
tar xfva sile_0.10.15.orig.tar.xz
cd sile-0.10.15

# clone bzr repo of debian build
bzr branch --use-existing-dir lp:sile .

# install all build deps
sudo mk-build-deps -i

# update debian changelog with new entry
dch -i

# rebuild source package
debuild -S -sA

# save packaging changes
bzr diff
bzr commit -m "Update groovy to v0.10.15"
bzr push :parent

# updload artifacts
cd ..
dput ppa:sile-typesetter/sile sile_0.10.15-1ppa1~ubuntu20.10_source.changes
```