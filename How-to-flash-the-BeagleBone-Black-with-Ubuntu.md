We need Ubuntu running to the BeagleBone Black to install the latest version of ROS on it.

Here's the process:

#Make an SD card with the flasher using these instructions
[http://elinux.org/BeagleBoardUbuntu](http://elinux.org/BeagleBoardUbuntu)

#Flash the beaglebone

- Put the SD card in the BBG SD card slot
- Power the beaglebone
- You should see the cylon LED pattern appear after a bit if the flashing is underway
- Once all 4 leds go solid, the flashing process is done. Takes ~5 minutes.
- Unplug the BBG
- Remove the SD card and repower the BBG
- Try logging in
'''
ssh ubuntu@ADDRESS
'''
    - password is "temppwd"
- If you can log in as ubuntu, Ubuntu was successfully installed



