# Introduction

This is my fork/implementation of the SimpsonsTV project that appeared in Make Magazine ([ref link](https://www.makershed.com/products/make-magazine-volume-79-print)). It _should_ contain all of the 3D files, code, and other stuff that I implemented in my Simpsons TV Project.

This project will differ somewhat from the original because I hope to extend it with new or tweaked features.

No warranty is written or implied. This project may go the way of a lot of the other projects that I start and then never follow through on :-)

## Original Sources

Big thanks to Brandon Withrow for documenting and publishing this project!

* Source Guide: https://withrow.io/simpsons-tv-build-guide
* Source Thingiverse STL Files: https://www.thingiverse.com/thing:4943159
* Source Code: https://github.com/buba447/simpsonstv
* Make Magazine issue: https://www.makershed.com/products/make-magazine-volume-79-print

## Parts List

* Raspberry Pi Zero 2 W: Basic Kit: https://www.canakit.com/raspberry-pi-zero-2-w.html
  * Raspberry Pi Imager: https://www.raspberrypi.com/software/
* WaveShare 2.8inch Capacitive Touch:
  * Product Page: https://www.waveshare.com/2.8inch-DPI-LCD.htm
  * Product Wiki Page: https://www.waveshare.com/wiki/2.8inch_DPI_LCD
  * AliExpress Page: https://www.aliexpress.com/item/1005002543596064.html?spm=a2g0o.productlist.0.0.40e64e02EUYWGw&algo_pvid=5148cf31-4126-4dea-8b19-89c6ad3bcaf3&algo_exp_id=5148cf31-4126-4dea-8b19-89c6ad3bcaf3-17&pdp_ext_f=%7B%22sku_id%22%3A%2212000021074685927%22%7D
* STL: TV Front Panel: https://www.tinkercad.com/things/bERgO3fHVbq-swanky-amur
* STL: TV Body: https://www.tinkercad.com/dashboard

# Implementation Steps

## Raspberry Pi OS and Screen Integration
* Raspberry Pi Imager -> Raspberry Pi OS 32-Bit standard
  * CTRL+SHIFT+X: Add Network SSID + Password, SSH + password
* Download TBDO files from Wireshare Wiki ([Link](https://www.waveshare.com/wiki/2.8inch_DPI_LCD)): https://www.waveshare.com/wiki/File:28DPIB_DTBO.zip
  * Put TDBO files in /boot/overlays
  * Modify config.txt file:
    * Add: Config.txt code block from Wireshare Wiki ([Link](https://www.waveshare.com/wiki/2.8inch_DPI_LCD))
    * Add: `display_rotate=3 #1：90；2: 180； 3: 270`
    * Comment out: `dtoverlay=vc4-fkms-V3D`
* Touch Rotate:
  * `sudo apt-get install xserver-xorg-input-libinput`
  * `sudo mkdir /etc/X11/xorg.conf.d`
  * `sudo cp /usr/share/X11/xorg.conf.d/40-libinput.conf /etc/X11/xorg.conf.d/`
  * `sudo vi /etc/X11/xorg.conf.d/40-libinput.conf`
    * Find the 'libinput touchscreen catchall' section and add:
    * `Option "CalibrationMatrix" "0 -1 1 1 0 0 0 0 1"`
* Other Software:
  * `sudo apt install vim`


## 3D Print/STL

## Python Code
* PySide Install
  * mkdir -p ~/Projects/PiMiniTV/; cd ~/Projects/PiMiniTV.
  * `python -m venv env`
  * `source env/bin/activate`
  * `pip install pyside6`

