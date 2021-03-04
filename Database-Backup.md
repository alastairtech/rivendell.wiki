One of the most common things you should do with your Rivendell installation is backing the SQL database regularly. If you're making daily changes to your Rivendell Library we recommend doing a daily backup to both local and cloud storage. In this guide we'll show you how to both a local and cloud backup, as well as setting a **systemd service and timer** to automate the process daily.

#### Bash Script to Backup Your Database

Let's start by creating a folder in your home directory called **database_backup**. We'll be storing daily database backups in this directory.

```
mkdir database_backup
```


bash script that will backup your database locally. 