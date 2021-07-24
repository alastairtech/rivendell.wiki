Installing a fresh copy of Rivendell on Raspberry Pi OS (armhf and arm64) and Debian Buster (armhf, arm64 and amd64) isn't too hard. We have made an automated install script that will install Rivendell for the current sudo user, configure audio storage and set up a blank database. This will also install the required dependencies to build Rivendell from source should the need occur. This process will also install our repository for future updates and the [Debian Multimedia Packages]( https://deb-multimedia.org) repository, as some required audio codecs are no longer included in Debian Buster by default.

Make sure you have **wget** and **curl** installed before running the install process.

Run this command in a terminal to start the automated install process.
```bash
curl -L https://raw.githubusercontent.com/edgeradio993fm/scripts/master/install.sh | sudo bash
```
Post install you should run **rdadmin** to generate/configure your host settings.
***