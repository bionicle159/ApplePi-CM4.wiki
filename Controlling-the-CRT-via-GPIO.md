Thanks to Nerdhut.de for providing documentation

Parts needed:

Mini-fit jr 14 pn/ cut down atx connector
74AHCT125 - Quad Level-Shifter (3V to 5V)
Pi 4 or newer

Code:

Enabling the ALT2 (DPI) Mode of the GPIO
As mentioned, the mode is enabled by loading the correct Linux Device Tree overlay. But first, you’ll have to disable I2C and SPI, because those will conflict with some of the video pins. To do that, edit the config.txt file:

`sudo nano /boot/config.txt`

In that file, comment out the following two lines:

`dtparam=i2c_arm=on
dtparam=spi=on`

They should now look like this:

` # dtparam=i2c_arm=on`
`  # dtparam=spi=on`
Once that’s done, put the GPIO in the Alt2 mode by loading the DTO:

`# 24-Bit mode`
`dtoverlay=dpi24`
`# 18-Bit mode`
`# dtoverlay=dpi18`

Note that both DTOs are already installed by default. They are located in the following folder:

`/boot/overlays`