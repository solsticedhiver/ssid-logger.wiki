This is an example setup on archlinux-arm to run _ssid-logger_ on a **rpi0** (not W)

## The hardware

So you need a device running linux (here we are going to use a raspberry pi 0, running on a powerbank), a gps device, and a network interface able to run in monitor mode.

I personnaly use:
  - a Tp-Link TL-WN722N
  - a ublox-7 mouse gps
  - a small USB hub
  - a "small" 5000mAh power bank
  - a 90° angle USB cable
  - a 90° angle micro USB to USB adapter

I also use **archlinux-arm**, but it will work fine on raspbian (aka raspberry pi OS), with some tweaking. I might post a new tutorial geared toward rapsbian.

**Note: As of 2021-03-25, I have some issue with this setup and any 5.x kernel. So I have switched back to the last kernel of the 4.y series (4.19.97), by using a package repo like http://tardis.tiny-vps.com/**

## ssid-logger
We need to install the dependancy for ssid-logger, i.e. gpsd (libgps), libpcap, libpthread, libnl and libnl-genl, libgps, libsqlite3

Let's install that:

    sudo pacman -S libpcap gpsd sqlite3 meson ninja

Then clone ssid-logger repo, and compile it:

    git clone https://github.com/solsticedhiver/ssid-logger.git
    cd ssid-logger
    meson build -Dblink_rpi0_led=1
    ninja -C build

## The blinking LED
ssid-logger will blink the rpi0 led to signal a GPS fix or not. This is a simple way to know it is working fine.

We need to tweak the config files to avoid the led to blink at every I/O on the SD card.

We need to add this to `/boot/config.txt`

    # Disable the ACT LED on the Pi Zero.
    dtparam=act_led_trigger=panic
    dtparam=act_led_activelow=on

## The GPS
You need to configure gpsd to use your GPS device. Most of the time, there is not much to do.

What we need to do, is to use the timestamp retrieved by the gps device to update the system clock, as the rpi0 (as other rpis), does not have a RTC clock (unless you add one with a HAT device).

There is a tutorial https://wiki.archlinux.org/index.php/Network_Time_Protocol_daemon#Using_ntpd_with_GPS to setup ntpd with gpsd. But I was not able to make it work and ntpd refused to synchronise the system clock, during my trials.

So instead, I used *chrony*.

    sudo pacman -S chrony
    
You can add these lines at the end of `/etc/chrony.conf`

    # use gpsd socket to syncrhonise clock too
    refclock SHM 0 refid GPS precision 1e-1 offset 0.9999 delay 0.2
    refclock SOCK /var/run/chrony.ttyACM0.sock delay 0.0 refid SOCK

Then

    sudo systemctl enable chrony

## A glue shell script

Then we need to run *ssid-logger* at boot. I made a helper shell script. A systemd service run that script at boot.

The script does this:
  - it tries to connect to some known SSID/BSSID.
  - if it connects, then it stops, and optionnaly upload any previous logged data to wigle.net
  - if it can't connect, then continue
  - turn interface in monitor mode
  - then launch ssid-logger

The script is a bit uggly I think. I need to post this script somewhere

### A-GPS (i.e. Assisted GPS)
It also tries to do A-GPS for the ublox-7 device I got. Because it is otherwiese sometimes quite slow to get a 3D fix. I am using for this a fork I made. It is available at https://github.com/solsticedhiver/ublox-agps
