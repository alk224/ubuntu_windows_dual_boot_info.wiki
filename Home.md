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


