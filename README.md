# manifests-embedded

1. Install Google Repo

```
# Google Repo from stock repos has some troubles, better install like it

mkdir ~/bin/

curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo

```

2. Init repo and clone

```
mkdir ~/owrt_rpi4
cd ~/owrt_rpi4
~/bin/repo init -u https://github.com/hedge-in-fog/manifests-embedded.git -b main -m owrt_rpi4.xml

repo sync -j `nproc`
```