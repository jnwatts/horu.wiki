* TODO:
 * Keypad? I2C? Own USB? USB-HUB?
 * Anything else from FRDM I need

# BOM
* [Molex 52271-3079](http://www.mouser.com/ProductDetail/Molex/52271-3079/): Existing board has a 30x1mm pitch ZIF socket (Triple check this.. might be 1.27mm?)
* [MKL25Z128VLK4](http://www.mouser.com/ProductDetail/NXP-Freescale/MKL25Z128VLK4/): Compatible with tmk_keyboard, pretty sure I've got the [FRDM-KL25Z](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freedom-development-platform-for-kinetis-kl14-kl15-kl24-kl25-mcus:FRDM-KL25Z) here somewhere
* [UX60SC-MB-5S8](http://www.mouser.com/ProductDetail/Hirose-Connector/UX60SC-MB-5S8): Used on HHKB, looks sturdy enough. Current design is USB-C: Cables and connectors may be too thick... need to find raw-cable with USB-C (or mini-B?) on end to solder in.
* [GSOT05C-E3-08](http://www.mouser.com/Search/ProductDetail.aspx?qs=S660mHfF5o3O8BVbua%252buVg%3d%3d): For USB D+/-, from FRDM
* [BLM18SG331TN1D](http://www.mouser.com/ProductDetail/Murata-Electronics/BLM18SG331TN1D/?qs=sGAEpiMZZMukHu%252bjC5l7YUIKxIeircBskzhX2YS0OLc%3d): For USB VBUS & shield, from FRDM
* [649-202112100010C4LF](http://www.mouser.com/ProductDetail/Amphenol-FCI/20021121-00010C4LF/) 10-pin SWD/JTAG header


# FW
* [tmk_keyboard](https://github.com/tmk/tmk_keyboard)
* [FRDM as programmer](https://mcuoneclipse.com/2013/04/21/using-the-freedom-board-as-jtag-programmer/)
* [FRDM as debugger](https://mcuoneclipse.com/2013/04/27/debug-external-processors-with-usbdm-and-freedom-board/)