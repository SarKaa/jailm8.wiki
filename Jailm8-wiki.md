# Welcome to the jailm8 wiki!

This is just like any other bootable version of checkra1n, but with lots of new features

## Requirements
* A usb drive with at least 200 Mb of storage
* An amd64 computer
* An idevice
* A usb cable to connect to the idevice

## Instructions

1. Download the latest release from [here](https://github.com/SarKaa/jailm8/releases)
2. Download the latest version of rufus from [here](https://rufus.ie/)
3. Plug in your usb drive, and open rufus
4. Select the iso you downloaded from step 1
5. Click start
**Warning: This will format your usb and delete all data, so make sure to make a backup of any important files**
6. Once the write process finishes, switch your computer off
7. Turn your computer on, but enter the bios settings or a one time boot menu using a hotkey (these are different depending on the computer)
8. Select your usb drive from the boot menu
9. It should say GRUB LOADING, and eventually load into checkra1n
10. To jailbreak normally, simply continue, otherwise follow the next part

## Project sandcastle
Before jailbreaking
1. Open checkra1n and click on the options tab
2. In the boot arguements box, type "-p" (no quote marks)
3. Continue jailbreaking normally, and you should be booted into whats called Pongo OS
4. Click quit in checkra1n
5. You should be at a command prompt
6. This step depends on the OS you wish to boot into:

To boot android, make sure you have run isetup on your device beforehand, and then type "android"

To boot into linux, which doesn't require any prior setup, simply type "linux"

7. You should boot into your desired OS

## Irecovery
If your device gets stuck in recovery mode, you can use the irecovery command to get it out of recovery

Simply type "irecovery -n" to get your phone out of recovery

To see all of the irecovery commands, type "irecovery -h"

## Chimera1n
This is an experimental feature, and I don't recommend using it, but if you do want to:
1. Restore rootfs with the loader app
2. Re-jailbreak with checkra1n, but do not open the loader app
3. Quit checkra1n, and enter the command prompt
4. Type the command "chimera1n"
5. Type in your ssh password, it should ask twice, the default is "alpine"
6. If all goes well, you should have bootstrapped your device with chimera1n
7. Download the new version of chimera1n (odyssey-rain) from [here](https://github.com/coolstar/Odyssey-bootstrap/raw/master/chimera1n-deploy-linux-macos.sh) and copy to your device, and run it over ssh or from mterminal

Note: The "chimera1n" command is half of the original chimera1n script by coolstar, and it transfers the other half to your device over ssh/sftp. This has not been tested properly, but I can guarantee that it does not have any excess code that breaks anything. The code is literally 99% made by coolstar, but has just been modified slightly to work without iproxy and wifi. There is a newer version of chimera1n, which needs to be installed from your device itself, as long as you run the chimera1n command from jailm8

## SSH
SSH is not fully tested, but it cannot harm your device unless you misuse it

To ssh onto your device, make sure it is jailbroken with checkra1n, and connect it to your computer with a usb cable and type "ssh -p 4444 root@127.0.0.1", or simply use the command "iterm"

## Additions
This is no longer just a checkra1n iso, it is now a tool for much more, which is why I am open to more additions, so feel free to ask by filing an issue [here](https://github.com/SarKaa/jailm8/issues/)
