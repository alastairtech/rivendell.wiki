Most of the time your MicroSD card won't provide anywhere near enough storage for you database of audio. We also don't recommend storing audio on the MicroSD card if you can help it. MicroSD has a finite life when it comes to read and writes, you may only get a couple of years usage or less from a standard MicroSD card. This guide will show you how to set up an external drive as your audio storage on Rivendell.

A bit of housekeeping to start with. We need to make sure autofs is installed. This will make sure your external storage is mounted when you boot up your system.

```bash 
sudo apt install autofs
```

