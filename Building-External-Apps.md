# Building External Apps
External apps are similar to internal apps in that they are compiled and linked with the rest of the firmware, but at the link stage a fake memory address range is specified for each external app in the "external.ld" file.  After linking, the external apps are removed from the firmware image and extracted to separate files.  Note that LTO optimization cannot be used when linking the external apps, to prevent the linker from attempting to share code between external apps.

## export_external_apps.py
The export_external_app python script edits each external app image to (1) replace the fake memory addresses used during the linker stage with actual RAM addresses where the external app will be loaded to be executed, (2) append any needed baseband image, and (3) adds a file checksum to verify integrity during the untar process.

### External App Address Replacement
As example, if the fake address range of an app is 0xADC00000 to 0xADC07FFF, this python script will search the external app file for values in this range and replace them; it ASSUMES that they are pointers to memory addresses within this app.  If the app image contains a value where the high byte is 0xAD but the next most significant byte is potentially an address within a different app, a warning message is displayed such as the following.  This message implies that code within the indicated app may be attempting to use code within another app (but since the LTO optimization is disabled, it is most likely that this warning message is a false positive and the value found could just be a code instruction or raw data):

    `WARNING: External code address 0xadb01234 at offset 0x1000 in tetris.himg`

### External App Baseband Images
Baseband modules for external apps are created exactly the same as baseband images for internal apps, but they are omitted from the firmware ROM and appended to the external app image using the python script mentioned above.

### External App Checksum
The checksum used for external app image files is simply a uint32 sum of all 32-bit values in the image file, with the sign finally inverted such that the total (including checksum) will sum to 0 if it's a valid image.  This simple checksum method is used for speed (CRC32 would be slower).

## make_spi_image.py
The make_spi_image python script ...