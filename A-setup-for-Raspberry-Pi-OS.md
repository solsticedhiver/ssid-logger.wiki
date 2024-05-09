This is an example setup on Raspberry Pi OS to run _ssid-logger_ on a **rpi0** (not W)

## The hardware

So you need a device running linux, a (USB) GPS device, and a (USB) wifi device able to run in monitor mode.

I personnaly use:
  - a raspberry pi 0, running on a powerbank
  - a TP-Link TL-WN722N
  - a BN-808 (ublox 8 based) mouse gps
  - a small USB hub
  - a "small" 5000mAh power bank
  - a 90° angle USB cable
  - a 90° angle micro USB to USB adapter

I also use **Raspberry Pi OS**.

## ssid-logger
We need to install the dependancy for *ssid-logger*, i.e. gpsd (libgps), libpcap, libpthread, libnl and libnl-genl, libgps, libsqlite3

Let's install that:

    sudo apt install pkg-config libpcap0.8 libpcap0.8-dev libnl-3-200 libnl-3-dev libnl-genl-3-200 libnl-genl-3-dev gpsd libgps28 libgps-dev libsqlite3-dev libsqlite3-0 meson ninja-build

Then clone ssid-logger repo, and compile it:

    git clone https://github.com/solsticedhiver/ssid-logger.git
    cd ssid-logger
    meson setup build
    meson compile -C build

## The blinking LED (optional)
*ssid-logger* can blink the rpi0 led to signal a GPS fix or not. This is a simple way to know it is working fine.

When *ssid-logger* is running, it will blink the rpi0 led:
  - if the GPS has a fix, then blink once every 3.5 seconds
  - if the GPS does not have a fix, then *ssid-logger* will blink the morse prosign WAIT which is dot-dash-dot-dot-dot and wait around 5 seconds

Timing is configurable in `config.h.in` (look for DOT_LENGTH which is the dot duration in morse code)

For this to work, we need to tweak the configuration of the rpi to avoid the led to blink at every I/O on the SD card.

Let's add the following to `/boot/config.txt`

    # Disable the ACT LED on the Pi Zero.
    dtparam=act_led_trigger=panic
    dtparam=act_led_activelow=on

Then, recompile *ssid-logger* with the *blink_rpi0_led* feature enabled:

    meson setup build -Dblink_rpi0_led=1
    meson compile -C build
    
## The GPS
You need to configure *gpsd* to use your GPS device. Most of the time, there is not much to do.

*ssid-logger* will ALWAYS use the GPS time, which is accurate, and does not depend on the system time.

### Setting system time from GPS (optionnal)
One can use the GPS device, to update the system time of the rpi0.

The rpi0 (as other rpis), does not have a RTC clock (unless you add one with a HAT device).

There is a tutorial https://wiki.archlinux.org/index.php/Network_Time_Protocol_daemon#Using_ntpd_with_GPS to setup ntpd with gpsd. But I was not able to make it work and ntpd refused to synchronise the system clock, during my trials.

So instead, I used *chrony*.

    sudo apt install chrony
    
You can add these lines at the end of `/etc/chrony/chrony.conf`

    # use gpsd socket to synchronise clock too
    refclock SHM 0 refid GPS precision 1e-1 offset 0.9999 delay 0.2
    refclock SOCK /var/run/chrony/chronyd.sock delay 0.0 refid SOCK

You need to check that ttyACM0 is really your GPS device, otherwise you need to change it.

And don't forget to use `-n` option when running **gpsd**. You need to change the file `/etc/default/gpsd`, the `GPSD_OPTIONS` line must include `-n`.

## A glue shell script

Then we need to run *ssid-logger* at boot. I made a helper shell script. A systemd service run that script at boot.

The script does this:
  - turn the interface in monitor mode
  - launch ssid-logger

### A-GPS (i.e. Assisted GPS)
Most of the time with recent GPS device, the TTFF (time to first fix) is short.

Otherwise, you make use of another project I made available at https://github.com/solsticedhiver/ublox-agps It will alow you to do A-GPS for ublox based GPS devices.
