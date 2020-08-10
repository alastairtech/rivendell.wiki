Most of the time your MicroSD card won't provide anywhere near enough storage for your database of audio. We also don't recommend storing audio on the MicroSD card if you can help it. MicroSD has a finite life when it comes to read and writes, you may only get a couple of years usage or less from a standard MicroSD card. This guide will show you how to set up an external drive as your audio storage on Rivendell.

A bit of housekeeping to start with. We need to make sure autofs is installed. This will make sure your external storage is mounted when you boot up your system. Use the following command in a terminal.

```bash 
sudo apt install autofs
```
You may already be aware that Rivendell stores audio files in the **/var/snd** directory of your system. What we're going to do is point that directory to an external drive. In our example guide, we'll be using a 500GB Samsung T5 external SSD USB drive, which is located on our system here: **/dev/sda1**.

Plug in your external drive to your system. Now we need to figure out what your system has called it. We recommend using **Gnome Disks** to find that information. You can normally find it under **System** or **Accessories**. Usually, it's called **Disks**. If it's not installed use the following command to install it.

```bash
sudo apt install gnome-disk-utility
```
In **Disks** you should see your external drive listed. Select it and you'll see all that disk's information. At this stage, you can choose to format your external drive. We recommend the **ext4** format or **exFAT** if you need Windows compatibility. A guide on doing this cane her found [here](https://linuxhint.com/gnome_disk_utility). The part we need to know is what the system has called the device. You can find this listed as **Device**. Our device has been listed as **/dev/sda1**. Make a note of that.

Next, still using Disks, we need to tell the system to mount **/dev/sda1** to **/var/snd**. Click on the **Additional Partition Options** button, which looks like two cogs. Select **Edit Mount Options...**. Make sure **User Session Defaults** is switched off. Tick the **Mount at System Startup** option. Now in the **Mount Point** box enter **/var/snd**. Now click the **OK** button and enter your password.

Now restart your device. Once restarted you can double-check if your external drive has mounted correctly using **Disks**. Select your drive and at the bottom of the information it should say **Mounted at /var/snd**.
