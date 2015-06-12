LVM is a logical volume manager. It joins underlying physical partitions into a pool which can be divided to virtual partitions. Since there are no real partition layout changes, hard bricking is a lot more difficult (but not impossible).

You may have BlePart installed previously, it makes no difference. You can use stock partition layout.

**WARNING: LVM requires you to install LVM compatible ROMs. Do not install non-LVM ROM if you have LVM installed.
All your data will be wiped.**

###Current space division
If you would like to change this, open the zip META-INF/com/google/android/update-binary, find the partition sizes, and modify data partition size (make sure you do not set the size bigger than available).

* System - 800MiB
* Cache - 10MiB
* Data - 2000MiB
* Internal SD - rest of the free space

##Requirements
* LVM-compatible recovery installed
* Strongly recommended: Unlocked pink screen

##How to install
1. Download the flashable zip from [BasketBuild](https://basketbuild.com/devs/LegacyHuawei/partitions)
2. Save it to your phone's EXTERNAL SD card
3. Reboot to recovery
4. Install the zip from your external SD
5. Your phone will automatically reboot in 3 seconds

##How to uninstall
###Method 1
1. Download the flashable zip from [BasketBuild](https://basketbuild.com/devs/LegacyHuawei/partitions)
2. Save it to your phone's EXTERNAL SD card
3. Reboot to LVM recovery
4. Install the zip TWICE (first time it will notify you LVM is installed, second time it uninstalls it)
5. Your phone will automatically reboot in 3 seconds

###Method 2
1. Install any non-LVM recovery (TWRP recommended as some older CWM recoveries cannot format vfat properly)
2. Reboot to recovery
3. Wipe/Format system, data, cache, internal storage partitions (and repair file system if errors occur)
4. Reboot recovery

###Method 3
1. Install stock ROM