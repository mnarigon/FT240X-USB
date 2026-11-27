## An FT240X-based parallel to USB converter

![3D Model](./images/image00.png)

### Description

This is an FT240X-based parallel to USB converter intended as an option for John Monahan's S-100 bus computer boards.

Revision A is the first and only version. The files in the directory as\_manufactured are what I sent to the board manufacturer and should be the same as the files in the gerber directory.

The FT240X is FTDI's 5V-tolerant parallel to USB transceiver so it is not quite a drop-in for FT245R designs.

5V-tolerant means even though the I/O is 3.3V CMOS logic, the I/O pins can be driven by 5V logic. On output the I/O pins drive to approximately 2.6V, which is above the 2.4V level for TTL "HIGH" signals. So, it is compatible with most TTL designs. I have tested using John Monahan's Z80 SBC S-100 bus board.

The converter has three power pins:
- PORTVCC (pin 9) - 5V from the USB bus. Can be connected to EXTVCC to be "bus-powered".
- EXTVCC (pin 8) - 5V input to the FT240X. This can come from PORTVCC or from the S-100 board 5V to be "self-powered".
- VCCIO (pin 7) - This should remain unconnected for 5V systems as it is connected to 3.3V on the converter board.

**NOTE: VCCIO (pin 7) should not be connected on John's boards.** Clip or bend out VCCIO (pin 7).

I use an inexpensive SparkFun hot air rework station for SMD board assembly. Set the rework station for a low volume of air and 340C to basically produce a bubble of heat 1-2 cm from the tip. Too much air volume will dislodge the components while you are trying to solder them.

I use a Weller WESD51 soldering station with a PES51 handpiece and an ETS tip for hand touch-up and for the through-hole and shield pads, again set to 340C.

I used 60/40 leaded solder and Chip-Quik SMD291 tack flux. I tried hand soldering with lead-free solder paste but I had problems getting enough heat to melt the solder without melting plastic parts.

I have an AmScope 10X binocular inspection scope I got surplus that I use for verifying part positioning and solder joints.

You want to pre-tin the pads with the appropriate amount of solder before soldering the component to the board. You want a slight pillow of solder on each pad. I would tin with the Weller and then while the solder was still liquid tap the board against the work surface to dislodge excess solder. Use the rework station to reform the solder on the pads. Then apply tack flux to hold the components in place while doing the final soldering with the rework station.

Quantity 5 boards was roughly $12 with tax and two-week shipping. Parts for 5 boards was roughly $50 with tax and one week shipping.

### Design Files

The design files are for KiCad 10. The .zip file in the as\_manufactured directory is the exact package I sent to the board manufacturer.

The board fabrication parameters are FR4, 2-layer, 1.6mm thickness, OSD, 1 oz copper, and tented vias. 

There is a BOM in the documents folder with manufacturer and Digikey part numbers.

### Assembly Steps

The assembly steps I used are:
- Mount the 24-SSOP transceiver. The silk-screened triangle indicates pin 1. After soldering inspect the pins to ensure there are no solder bridges and each pin is in contact with its pad. You want to see a fillet of solder between each pin and its pad - if there isn't a fillet then it is likely a cold joint. If you have a solder bridge then you can reheat the bridging solder and use a cotton swab dipped in flux to wipe off the excess.

![U1 transceiver](./images/image01.png)

- Mount the mini-USB connector. Dry mount the connector first to ensure that the leads contact the pads and adjust the leads if they don't. Use clamping tweezers to hold the connector to the board while soldering. As the solder melts, this will ensure that the leads remain in contact with the pads and the registration pins seat fully. Then, use the Weller to solder the shield pads.

![CN1 connector](./images/image02.png)

- Mount the front passives. Ensure the correct polarity for the tantalum capacitor C1. The silk-screened line indicates the positive anode end.

![front side](./images/image03.png)

- Mount the back passives.

![back side](./images/image04.png)

- Replace pins 1 and 9 on each 9-pin SMD pin connector header with pins from the THT pin connector header. Ensure all the SMD pins are level and in contact with the plastic header.

![pin headers](./images/image05.png)

- Make sure the through holes for the pin connector header are clear. Mount the pin connector headers by first soldering the SMD pins. Then, use the Weller to solder the through-hole pins.

### Programming

The program FT\_PROG is available from the FTDI website and is used to configure the FT240X firmware. I programmed the following values:
- FT\_EEPROM > Hardware Specific > Port A > Driver - select VCP
- FT\_EEPROM > Hardware Specific > CBUS Signal > C5 - select PWREN\#
- FT\_EEPROM > Hardware Specific > CBUS Signal > C6 - select Tristate
- FT\_EEPROM > Hardware Specific > IO Pins > DBUS - select Slow Slew, 8mA, Schmitt
- FT\_EEPROM > Hardware Specific > IO Pins > CBUS - select Slow Slew, 8mA, Schmitt

When you first plug in the converter to USB, Windows should search for drivers and automatically select the correct one.

On Windows 7 (old PC, I know, long story) it should install both a USB Serial Converter Driver and a USB Serial Port Driver, and a serial COM port should show up in Device Manager.

If Windows does not install both drivers, or a serial COM port doesn't show up, program the converter using FT\_ProG especially noting the selection of VCP as the driver. Then, uninstall whatever driver Windows selected (usually just the USB Serial Converter Driver) by selkecting the converter in Device Manager and right-clicking uninstall, and unplug, and the re-plug-in the converter. The VCP driver creates the serial port.

Note that you can use a bit of wire-wrap wire to connect pin 9 to pin 8 to enable the bus-powered mode. This allows you to program the firmware with the converter standalone and just connected to the PC with a USB cable.

### License Notes

The design files are licensed according to the file license.txt.

The FT240X symbol and the USB connector footprint were generated by me based on the respective component specification sheets. The USB connector 3D STEP file comes from the vendor. Otherwise, the symbol, footprint, and 3D STEP files come from the KiCad libraries with minor modifications by me.
