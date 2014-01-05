# Using your iPod or portable media player with Clementine

# Introduction

Starting from version 0.5 Clementine has support for iPods, MTP devices (also known as Microsoft PlaysForSure) and USB mass storage devices.

<table>
  <tr><td><b>Device</b</td><td><b>Windows</b></td><td><b>Linux</b></td><td><b>Mac</b></td></tr>
  <tr><td><b>iPod classic</b></td><td><font color="red">unsupported</font></td><td><font color="green">supported</font>, requires libgpod</td><td><font color="green">supported</font></td></tr>
  <tr><td><b>iPod Touch, iPhone 3G/3GS</b></td><td><font color="red">unsupported</font></td><td><font color="green">supported</font>, requires libgpod and libimobiledevice</td><td><font color="green">supported</font></td></tr>
  <tr><td><b>MTP</b></td><td><font color="red">unsupported</font></td><td><font color="green">supported</font>, requires libmtp and GIO</td><td><font color="darkorange">flaky</font></td></tr>
  <tr><td><b>USB mass storage</b></td><td><font color="red">unsupported</font></td><td><font color="green">supported</font></td><td><font color="green">supported</font></td></tr>
</table>

When you plug in a device it should show up automatically in the Devices tab on the left of the Clementine window.  Double clicking on the device will open it and start searching for songs inside.  You can copy songs to a device by right clicking them in the library or the playlist and selecting *Copy to device*.

http://www.clementine-player.org/screenshots/wiki/devices-small.png

# Types of device

## iPods

Clementine uses [libgpod](http://www.gtkpod.org/wiki/Libgpod) to read and write the iTunes database on your iPod.  This is installed automatically if you download a binary package of Clementine, but if you are compiling from source make sure you have the libgpod and libgpod-dev packages installed before you start.

The classic iPod or iPod shuffle appear as USB mass storage devices are mounted and accessed directly by Clementine, but the iPod touch, iPhone and iPad use a different protocol and Clementine uses [libimobiledevice](http://www.libimobiledevice.org/) to access them.  libimobiledevice requires usbmuxd.

- **Show a list of songs:** <font color="green">works</font>
- **Copy songs to device:** <font color="green">works</font>
- **Copy songs from device:** <font color="green">works</font> for iPod classic, <font color="red">doesn't work</font> for iPod Touch, iPhone, iPad
- **Play songs:** <font color="green">works</font>
- **Find out which files are supported:** <font color="green">works</font>

## MTP

On **Linux** and **Mac**, MTP ([Media Transfer Protocol](http://en.wikipedia.org/wiki/Media_Transfer_Protocol)) devices are supported in Clementine through [libmtp](http://libmtp.sourceforge.net/).  If you are compiling from source make sure you have the libmtp and libmtp-dev packages installed before you start.

On **Linux** you also need GIO and GVFS installed to be able to detect MTP devices.

MTP devices can sometimes be a bit temperamental.  If you have problems copying songs to your device try unplugging it and plugging it back in, or restarting it.

- **Show a list of songs:** <font color="green">works</font>
- **Copy songs to device:** <font color="green">works</font>
- **Copy songs from device:** <font color="red">doesn't work</font>
- **Play songs:** <font color="red">doesn't work</font>
- **Find out which files are supported:** <font color="green">works</font>

## USB mass storage

Other USB devices that aren't music players, such as USB flash disks or memory cards, usually support the Mass Storage protocol.  Clementine treats these as normal folders containing music, much like it does with the folders you add to your library.  When you copy songs to a mass storage device you are able to choose a naming scheme for the filenames, this works in the same way as the Organise dialog.

On **Linux** Clementine uses either DeviceKit or GIO to detect mass storage devices.  Clementine will try to mount devices as soon as you plug them in, but if a device doesn't show up try mounting it manually (using your file browser or the commandline).

- **Show a list of songs:** <font color="green">works</font>
- **Copy songs to device:** <font color="green">works</font>
- **Copy songs from device:** <font color="green">works</font>
- **Play songs:** <font color="green">works</font>
- **Find out which files are supported:** <font color="red">doesn't work</font>

# Automatic Transcoding

Clementine will try to find out what file formats your device can play and automatically convert any songs you try to copy across.  If you want to turn off this behaviour, or change your preferred file format, right click on the device and choose *Device properties...*, then go to the *File formats* tab.

http://www.clementine-player.org/screenshots/wiki/devices-fileformats.png