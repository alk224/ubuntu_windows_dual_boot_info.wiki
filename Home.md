### ubuntu_windows_dual_boot_info wiki  

**Partition scheme:**  

To facilitate both operating systems running without conflict on a single drive, I first used another Linux computer with an external SATA adapter to partition my drive with gparted. This is a new drive, and I will be doing clean installs of each OS on 128GB partitions. The Windows partition is formatted NTFS, and the Ubuntu partition is ext4. About 675GB is formatted NTFS for the shared partition, and the remainder, ~8GB is formatted Linux swap to match my 8GB RAM. My computer has a UEFI motherboard, so I used a GPT partition table to create this scheme.  

![partition scheme](https://github.com/alk224/ubuntu_windows_dual_boot_info/blob/master/img/img001.png)  

**Backup system drive:**  

Before I start, I make sure my computer is backed up. On Windows I use Genie Timeline, so I have an uncompressed backup available that I can just copy back to my data partition once the install is done. I confirm the backup is complete.  

**Identify hardware to ease driver installation later:**  

I also want to ensure that I painlessly get my system drivers back in place. Windows has simplified this chore over the years, but I don't necessarily trust that it will get everything right. To be sure, I will generate a system profile with [Belarc advisor](http://www.belarc.com/free_download.html). This will provide a file I can reference later if I am having trouble installing one or more pieces of hardware. Here is a portion of the profile I generated from my laptop before beginning the install:  

![belarc profile](https://github.com/alk224/ubuntu_windows_dual_boot_info/blob/master/img/img002.png)  

**Get Windows 10 Product Key:**  

I also make sure I have my Windows10 Product Key available. The easiest way is to harvest it from the OS. Open a an elevated terminal (choose "run as administrator") and type the following to get your product key:  

    wmic path softwarelicensingservice get OA3xOriginalProductKey  

Here is my result, with my key blurred out of course:  

![win10 key](https://github.com/alk224/ubuntu_windows_dual_boot_info/blob/master/img/img003a.png)  

**Download iso files and prepare installation media:**  

I also downloaded iso files and made USB drives into system-specific installation media. For Windows 10, use the [media installation tool here](https://www.microsoft.com/en-us/software-download/windows10/). For Ubuntu, [follow instructions here](http://www.ubuntu.com/download/desktop/create-a-usb-stick-on-windows). For compatibility reasons I will be using Ubuntu 14.04.1 for my install. Someday I will upgrade to version 16.

![win10 key](https://github.com/alk224/ubuntu_windows_dual_boot_info/blob/master/img/img004.png)  

**Remove the old drive, put in the new one:**  

Now that everything is in place, I can get to work. First, I open the bottom of my computer, remove the old drive, and replace with the new one that I formatted as above.

**Start with Windows installation:**  

Insert the Windows 10 installation USB media and turn your system on. Some systems may require you to adventure into the BIOS settings to permit booting from USB. Either I had already done this during an earlier clean install, or it was already set up for USB boot and my computer booted right into Windows 10 setup. After clicking "Install now" the computer took a little bit while a "Setup is starting" screen just sat there. Eventually I click through the license agreement (I read it, no human cent-i-pad for me), and choose "Custom: Install Windows only (advanced)" on the next screen. Windows tells me my drive is formatted with an MBR partition table and my EFI system won't like it. This despite choosing GPT table in gparted, but I will simply try to recreate the partitioning scheme as originally planned, just starting with the Windows install. Using the partitioning tool in the Windows installer, I delete all of the existing partitions so that I can create a new first partition (128000MB) for Windows installation, just as before. This created 4 partitions for Windows which is probably why it didn't want to work before. 806.5GB remains as unallocated space at the end of the drive. I highlight Drive0 Parition 4 (Primary) and click "Next." This initiates the Windows installation and I can do something more useful for a while. At some point it asks to connect to a network, so I do so, and then choose "Use Express Settings" as I establish my settings. I skip the Microsoft Account screen because I don't use such things, and then set up my personal account. I still don't know how to use Cortana or if it is even helpful, so I also skip that part. Windows goes into its large font, color-changing, try-to-stay-calm-while-your-computer-does-apparently-nothing cycle for a while. I'm happy to only have to endure this once. After changing a few things that annoy me about bare Windows installs (background, task bar settings mostly), I shut down and prepare to install Ubuntu and finish partitioning the drive before migrating any files from my backup. 

**Essential modifications in Windows before installing Ubuntu:**  

Because I have UEFI, I need to do the following now, or my Ubuntu install will ruin my Windows install. I learned this the hard way! Go to system settings, then "System," "Power & Sleep," "Additional Power Settings." From here, choose "Choose what the power buttons do." Click "Change settings that are currently unavailable" and uncheck "Turn on fast startup," then choose "Save changes." Now power off the computer, remove the installation media and boot into BIOS (enter key on my system). In the BIOS I go to "Security" and select "Secure Boot." Now I disable Secure Boot and save and exit. BIOS changes with hardware so you may not see exactly the same thing, but you still must disable Secure Boot. I let Windows boot to the login screen and then power off.  

**Ubuntu installation:**  

I insert the Ubuntu installation USB media and power the computer on. I chose not to alter the boot order in my BIOS, so I use the Enter key to allow me to select which device to boot from and choose USB. This takes me to the familiar grub menu and I select "Install Ubuntu". I select English as language and select "Download updates while installing" and "Install this third-party software." There is a bit of a delay while the installer thinks before moving on. The next screen (Installation type) is where you make changes to the partitioning scheme. I wish to leave my Windows install alone and add an Ubuntu install while leaving still more space for the additional partitions, so I choose "Something else." This takes me to the partitioning tool and I need to make use of the free space rather than messing with the partitions that Windows just established. I select "free space" by clicking on the line (not the box that says format), and then click the "+" sign to add a new partition. I first need to make a place for the boot loader, so I will start with a 300MB partition (ext4) and select "/boot" for "Mount point." Then I need a partition for the Ubuntu system. This will be a 128000MB Primary partition at the beginning of the free space using ext4. Mount point is "/". Next I create a swap space, also at the beginning, size 7680MB. This switches the order of partitions from the initial plan, but it shouldn't matter. I will add the NTFS data partition after the two OSes are in place. I now have 7 partitions (the 4 Windows partitions plus the /boot, /, and swap I just added). I indicate the device for boot loader to match the /boot partition (or you will break Windows), and click "Install now". On the screen where you enter your user name, I choose "Log in automatically" because I find that super annoying. Do note this is less secure. The Ubuntu install goes relatively quickly compared to Windows, but I still have time to do something else. At the end of the install I shut down the computer and remove the installation media.  

**Try to boot each OS:**  

I turn on the computer and it goes right to the grub menu. This is important for a dual-boot system because it gives you the option of which OS to boot every time you turn it on or reboot. Ubuntu boots my default and after declining to upgrade to 16.04 I make a few little adjustments to Ubuntu like I did with Windows before rebooting to check the Windows side is still intact. Windows appears to boot normally. I log in to be sure nothing else is wrong, and then reboot back to the Ubuntu side.

**Finishing the disk partitions from Ubuntu:**  

I need to install some tools right now to make my life easier. They are, gparted which I will use for partitioning the rest of the drive, ntfs-3g so that Ubuntu will do this properly, allowing Windows to also use the same partition, and git which I will need later on for setting up my Ubuntu install.  

    sudo apt-get install ntfs-3g git gparted  

It tells me that ntfs-3g is already up to date, so it will only be installing git and gparted. This takes only a few seconds and then I start gparted with sudo:  

    sudo gparted  

I select the remainder of the drive (696GB) and create as "Primary Partition" using ntfs filesystem. To help things out later, I add the Label, "Data." I use the check button to apply these changes and upon refresh, I see my 8th partition with the "Data" label and close gparted.

**Auto-mount data partition in Ubuntu:**  

First I need a place to mount my data partition to. Slightly confusingly, I will use the location "/mnt/storage" for this task. Start by creating a directory there:  

    sudo mkdir /mnt/storage  

Next I need to change my fstab file. Most guides will suggest to make a backup first, but "Danger" is my middle name... First I need to know the UUID of the data partition (partition 8). Execute:  

    sudo blkid  

This shows most of the partitions including the data partition (/dev/sda8). I copy the UUID of the partition (no quotes). Remember that copy/paste into/out of terminal in Ubuntu is ctrl-shift-c/v. Then I use nano to edit fstab:  

    sudo nano /etc/fstab  

I go to the bottom of the file and add the following including the comment line in case I need to change something years from now and forgot about this exercise:  

    ## mount data partition  
    UUID=4827B33E7910F8C0    /mnt/storage    ntfs-3g    auto,user,rw    0    0  

This gives it the UUID of the partition (unique to my drive here), tells it to use the mount point we just created, use the ntfs-3g driver, auto mount at boot, accessible to users, read/write access, skip file system checks. Now reboot back into Ubuntu.  

**Set up subdirectories in Ubuntu:**  

I will use gedit to edit my ~/.config/user-dirs.dirs.  

    gedit ~/.config/user-dirs.dirs  

There will be a list of all the usual folders you might find in a user's profile with a path set using the $HOME variable. In most of the lines I will replace this variable with the absolute path of the data mount point (/mnt/storage). I will leave the path alone for "Templates," "Public," and "Desktop." Templates and Public are specific to Ubuntu and this way my Windows and Ubuntu desktops will not get cluttered uniformly.  

**Set up subdirectories in Windows:**  

Reboot, booting into Windows this time. Open Windows Explorer and you will see the Data partition under "This PC." It shows up as drive D: on my system. Under "This PC" you can also see several items with look exactly like the list you just redirected on the Ubuntu side. Remember we are leaving "Desktop" alone, but we need to change paths for Documents, Downloads, Music, Pictures, and Videos. Starting with Documents, I right-click on it and choose "Properties." Select the "Location" tab. Click on the "Move" button, highlight drive D: in the destination window, and create a new folder called Documents. Since this is exactly what Ubuntu is also expecting, this should allow both OSes to address the same directory. Click Apply and agree to move everything over. Repeat for the other directories.  

**Adjust automatic download settings for other programs:**  

Mostly I am referring to web browsers here, but any other program which might try to just download things for some reason should know where the proper download location is. Just remember it is D:\Downloads for Windows or /mnt/storage/Downloads for Ubuntu.  

**Mount any external device where your backup resides and restore files:**  

I won't actually go into this here, but now I can reconstitute my computer. Since everything I really care about was on the Windows side, I will start with restoring files to Windows.  

**Sync software:**  

I use [insync](https://www.insynchq.com/) as my Google Drive client. This is important because I have an academic Google Drive account which offers "unlimited" storage (I think it's actually capped at 10TB). I'm nowhere close to using this, but now I can manage my academic account and my personal account from the same client. Since I am also a heavy Linux user, I need a good client for that side. I've used [Grive](https://github.com/Grive/grive) for Linux in the past with decent success, but it is a little cumbersome to set up and I wish I could say that my experience was problem-free. I suspect that the Drive client on my Windows computers did not play 100% nice with the Grive client on Linux. It is nice to have a single client for everything, though it did cost me a one-time fee of $20 for the insync client (money well-spent I think).  

I use [Mendeley Desktop](https://www.mendeley.com/) for managing my library of academic work. This also has a sync component. I opted to leave it completely out of the Linux side which I am using mostly for programming right now.  

I did NOT set up sync with insync for both sides of my dual-boot for fear of causing mega-confusion with the client. An email to the insync staff confirmed that this is a very real concern. I am running my sync only from the Windows side.  

**Other considerations:**  

**Bluetooth!!** I love my Bluetooth headphones for biking, but this protocol is such a headache sometimes. I recently heard on the radio that Apple is likely going to drop the 3.5mm headphone jack from their next phone and this would force everyone to use either Bluetooth or whatever specialized (read: expensive and proprietary) cable jack that iteration of iphone has instead. The host of the radio show about lost it over this notion because she feels that Bluetooth is still not very functional, that if you pair with your car you might have to re-pair with your computer, for instance. My main concern about Bluetooth audio is that at least some adapters have very substandard quality (like my 2015 Subaru Impreza, ahem!!), so I don't use Bluetooth in my car because the quality is so poor. But I do use it with my computer and I immediately ran into problems.  

Windows is mature enough that it paired right up with the headphones. Then I went into Ubuntu and immediately had trouble. Eventually I figured out I needed to add the [current ppa for the Blueman project](https://launchpad.net/~blueman/+archive/ubuntu/ppa) and everything paired up nicely (after wasting the better part of an afternoon). However I ran into a new problem when I booted back into Windows and the back into Ubuntu, the connection was all messed up on both sides. I discovered that when you restart your computer as opposed to turning it off and back on, the Bluetooth radio remains on, and even though I heard an audible "disconnect sound" from my headphones, the disconnection was not entirely complete. When I eventually tried turning the computer all the way off and then back on to switch sides, the Bluetooth continues to work flawlessly in Ubuntu, but with Windows I still have to re-pair. This is consistent with my previous experience that after using the headphones with my phone I then have to go through the exercise on Windows again.  
