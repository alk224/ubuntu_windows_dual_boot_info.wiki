### ubuntu_windows_dual_boot_info wiki  

**Partition scheme:**  

To facilitate both operating systems running without conflict on a single drive, I first used another Linux computer with an external SATA adapter to partition my drive with gparted. This is a new drive, and I will be doing clean installs of each OS on 128GB partitions. The Windows partition is formatted NTFS, and the Ubuntu partition is ext4. About 675GB is formatted NTFS for the shared partition, and the remainder, ~8GB is formatted Linux swap to match my 8GB RAM.

![partiion scheme](https://github.com/alk224/ubuntu_windows_dual_boot_info/blob/master/img/img001.png)


