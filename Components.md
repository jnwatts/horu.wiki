* TODO:
 * Keypad? I2C? Own USB? USB-HUB?
 * Anything else from FRDM I need

# BOM
* [Molex 52271-3079](http://www.mouser.com/ProductDetail/Molex/52271-3079/): Existing board has a 30x1mm pitch ZIF socket (Triple check this.. might be 1.27mm?)
* [MKL25Z128VLK4](http://www.mouser.com/ProductDetail/NXP-Freescale/MKL25Z128VLK4/): Compatible with tmk_keyboard, pretty sure I've got the [FRDM-KL25Z](http://www.nxp.com/products/software-and-tools/hardware-development-tools/freedom-development-boards/freedom-development-platform-for-kinetis-kl14-kl15-kl24-kl25-mcus:FRDM-KL25Z) here somewhere
* [UX60SC-MB-5S8](http://www.mouser.com/ProductDetail/Hirose-Connector/UX60SC-MB-5S8): Used on HHKB, looks sturdy enough
* [GSOT05C-E3-08](http://www.mouser.com/Search/ProductDetail.aspx?qs=S660mHfF5o3O8BVbua%252buVg%3d%3d): For USB D+/-, from FRDM
* [BLM18SG331TN1D](http://www.mouser.com/ProductDetail/Murata-Electronics/BLM18SG331TN1D/?qs=sGAEpiMZZMukHu%252bjC5l7YUIKxIeircBskzhX2YS0OLc%3d): For USB VBUS & shield, from FRDM
* [649-202112100010C4LF](http://www.mouser.com/ProductDetail/Amphenol-FCI/20021121-00010C4LF/) 10-pin SWD/JTAG header

# OpenSDA portion
* [MK20DX128VFM5](http://www.mouser.com/search/ProductDetail.aspx?R=0virtualkey0virtualkeyMK20DX128VFM5)
* [74LVC125AD-Q100J](http://www.mouser.com/ProductDetail/NXP-Semiconductors/74LVC125AD-Q100J/) buffer chip between K20 and KL25
* Same passives as above


# FW
* [tmk_keyboard](https://github.com/tmk/tmk_keyboard)