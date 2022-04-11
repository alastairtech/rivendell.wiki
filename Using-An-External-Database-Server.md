Depending on your set up you may want to store your Rivendell database on a more robust server/host. Rivendell uses MariaDB, which is a community-developed, commercially supported fork of the MySQL relational database management system (RDBMS), intended to remain free and open-source software under the GNU General Public License. The first half of this guide will help you set up an empty Rivendell database that workstations can connect to. The second half will guide you through moving an existing database to a new host.

**Installing MariaDB**

Depending on your Linux distribution you'll need to use the appropriate package manager to install MariaDB. For ARM devices you should normally use Debian's apt package manager.

*Debian*
```bash
sudo apt install mariadb-server
```

*Red Hat/CentOS/Fedora*
```bash
sudo dnf install mariadb-server
```

*Arch/Manjaro*
```bash
sudo pacman -S mariadb-server
```