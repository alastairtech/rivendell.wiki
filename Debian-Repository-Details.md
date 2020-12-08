If you would like to get updates via the APT package manager, run the command below to download and install the repo GPG Key.

```bash
wget -qO - https://7edg.org/repo/rivendellpi.key | sudo apt-key add -
```

Run this command to add our repository to your /ect/apt/sources.list file.

```bash
sudo echo "deb https://7edg.org/repo buster main" | sudo tee -a /etc/apt/sources.list
```

We do not recommend installing Rivendell directly from our repository as you will have to manually set a number of configuration options such as the mysql database and audio storage. Use the automated install to do the initial setup and then update your Rivendell install using **sudo apt update && sudo apt --only-upgrade install rivendell -y** when required.