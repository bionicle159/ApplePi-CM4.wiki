**Special thanks to Nerdhut.de for providing documentation**
>(source: https://nerdhut.de/2020/03/17/raspberry-pi-dpi-control-crt/)

# **Parts needed:**

* Mini-fit jr 14 pn/ cut down atx connector
* 74AHCT125 - Quad Level-Shifter (3V to 5V)
* Pi 4 or newer

# Code:

# Enabling the ALT2 (DPI) Mode of the GPIO

As mentioned, the mode is enabled by loading the correct Linux Device Tree overlay. But first, you’ll have to disable I2C and SPI, because those will conflict with some of the video pins. To do that, edit the config.txt file:

`sudo nano /boot/config.txt`

In that file, comment out the following two lines:

* `dtparam=i2c_arm=on`
* `dtparam=spi=on`

They should now look like this:

* ` # dtparam=i2c_arm=on`
* ` # dtparam=spi=on`

Once that’s done, put the GPIO in the Alt2 mode by loading the DTO:

* `# 24-Bit mode`
* `dtoverlay=dpi24`
* `# 18-Bit mode`
* `# dtoverlay=dpi18`

Note that both DTOs are already installed by default. They are located in the following folder:

`/boot/overlays`

# Configuring the video hardware

As mentioned earlier, the DPI mode can be configured by placing special attributes in the config.txt file. I wrote this small Java application that’ll allow you to quickly enter all the necessary information. It will then generate the attributes for you, and you only need to add them to the config.txt file:

This tool is universal and can also be used to create the configuration properties for other displays. The various fields and parameters are explained on the app’s download page. 
> https://nerdhut.de/software/raspberry-pi-dpi-calculator/

I used the following two attributes for the Macintosh Classic CRT:

* `dpi_output_format=0x76017`
* `dpi_timings=512 0 14 178 0 342 0 0 4 24 0 0 0 60 0 15667200 1`

Just add them to the end of the config.txt file.

# Configure the framebuffer and setup a custom video mode

You can either use a pre-configured timing mode, or define a custom one. In this case, no standard video-mode could be used to interface the display. Therefore, I had to define a custom video mode, which can be done by setting the following two flags in the config.txt file:

* `dpi_group=2`
* `dpi_mode=87`

This will make sure that the dpi_timings parameter, described above, is used by the driver when the Raspberry Pi boots up.

As the last step, the framebuffer has to be configured. I used the following settings for the Mac Classic CRT:

* `overscan_left=0`
* `overscan_right=0`
* `overscan_top=0`
* `overscan_bottom=0`
* `framebuffer_width=512`
* `framebuffer_height=342`
* `enable_dpi_lcd=1`
* `display_default_lcd=1`

The last two lines will make sure that the video signals get generated and that the DPI is used to output the contents of the frame buffer.

The overscan values can be used to center the image if it should be off-center. However, mine was fine right away, so I didn’t use those values.

# The completed config.txt file

These are all the lines I added to the config.txt file for the Macintosh Classic CRT:

* `dtoverlay=dpi24`
* `overscan_left=0`
* `overscan_right=0`
* `overscan_top=0`
* `overscan_bottom=0`
* `framebuffer_width=512`
* `framebuffer_height=342`
* `enable_dpi_lcd=1`
* `display_default_lcd=1`
* `dpi_group=2`
* `dpi_mode=87`
* `dpi_output_format=0x76017`
* `dpi_timings=512 0 14 178 0 342 0 0 4 24 0 0 0 60 0 15667200 1`

# Hooking everything up

**TLDR**

**(Using Quad buffer inbetween)**

> `* 1 - ground ¦ 8 - ground`

> `* 2 - ground ¦ 9 - one of the RGB pins (24, 17 or 8)`

> `* 3 - ground ¦ 10 - GPIO5 HSYNC`

> `* 4 - ground ¦ 11 - GPIO3 VSYNC` **_side with notch_**

> `* 5 - ground ¦ 12 - blank `

> `* 6 - blank  ¦¦ 13 - blank (for now...)`

> `* 7 - blank  ¦¦ 14 - blank`
***


Connect the HSYNC line of the Raspberry Pi (Physical Pin #5) and the VSYNC line of the Pi (Physical Pin #3) to the HSYNC and VSYNC lines of the display. Unfortunately, my display’s synchronization signals use a voltage of 0V and 5V for the digital LOW and HIGH state. However, the Raspberry Pi only outputs 3.3V. Therefore, I also needed to add a logic level converter to the two sync signals. Don’t forget to connect a ground wire of the display to a GND pin on the Pi (See fig. 4).

Next, connect the color lines of the Raspberry Pi to the display. This step varies, depending on your configuration and display. The following GPIO pins can be used to transmit the color information:

![The different colour modes for the R-Pi 4](https://nerdhutblog.files.wordpress.com/2020/03/dpi-color-pins.png?w=1024)

I used mode 7, which means that there are 8-bits per color. If you, however, use mode 3, for example, the red data-bits get transmitted on the GPIO pins 24 to 20, green pixel information gets sent over the pins 17 to 12, and blue over GPIO 8 to 4. This configuration allows you to use some GPIO pins for other tasks.

The Mac Classic’s display is a one-bit monochrome display, so I used a single color line to connect the data-line of the screen. That’s a very quick and dirty solution, and I’ll properly hook the screen up in another article. For now, this is all I needed to do:

![Rough Circuit Diagram](https://nerdhutblog.files.wordpress.com/2020/03/rpi-dpi-connections.png)

# Quick Breadboard Circuit (source = user:joefamoustoo)

![](https://i.imgur.com/nyPVlf6.jpeg)

**For further information, refer to the original Nerdhut article**
> https://nerdhut.de/2020/03/17/raspberry-pi-dpi-control-crt/