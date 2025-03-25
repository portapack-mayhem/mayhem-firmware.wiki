External apps are similar to internal apps in that they are compiled and linked with the rest of the firmware, but at the link stage a fake memory address range is specified for each external app in the "external.ld" file.  After linking, the external apps are removed from the firmware image and extracted to separate files.  This is quite different from baseband modules that are each compiled and linked separately, run on a different CPU (the M4), and communicate with the main firmware via a message protocol.  Note that LTO optimization cannot be used when linking the external apps, to prevent the linker from attempting to share code between external apps.

## export_external_apps.py
The export_external_app python script edits each external app image to (1) replace the fake memory addresses used during the linker stage with actual RAM addresses where the external app will be loaded to be executed, (2) append any needed baseband image, and (3) adds a file checksum to verify integrity during the untar process.

### External App Address Replacement
As example, if the fake address range of an app is 0xADC00000 to 0xADC07FFF, this python script will search the external app file for values in this range and replace them; it _assumes_ that they are pointers to memory addresses within this app.  If the app image contains a value where the high byte is 0xAD but the next most significant byte is potentially an address within a different app, a warning message is displayed such as the following.  This message implies that code within the indicated app may be attempting to use code within another app (but since the LTO optimization is disabled, it is most likely that this warning message is a false positive and the value found could just be a code instruction or raw data):

`    WARNING: External code address 0xadb01234 at offset 0x1000 in tetris.himg`

Note that the fake 0xADxxxxxx address range was selected for external apps based on few data values in this range in the firmware image, and because any firmware attempts to access this fake memory address range will trigger a GURU meditation fault.

### External App Baseband Images
Baseband modules for external apps are created exactly the same as baseband images for internal apps, are compressed, and execute from RAM on the M4 processor as all baseband modules do.  But, external app baseband images are omitted from the firmware ROM and are instead appended to the external app image using the python script mentioned above.

### External App Checksum
The checksum used for external app image files is simply a uint32 sum of all 32-bit values in the image file, with the sign finally inverted such that the total (including checksum) will sum to 0 if it's a valid image.  This simple checksum method is used for speed (CRC32 would be slower).

## make_spi_image.py
The make_spi_image python script creates the firmware ROM image by appending the baseband images and a simple checksum, and also checks to make sure there are no references to the "fake" memory address regions used for external apps mentioned above.  The checksum algorithm is the same as used for external apps, above.  A warning message similar to the one below may be displayed if data values are found in the firmware image that _might_ be an attempt to access a "fake" memory address region:

`    WARNING: Possible external code address 0xadb96ef0 at offset 0xb24a4 in portapack-h1_h2-mayhem.bin`

To determine if a warning message such as that above is real or a false positive, search for the mentioned external code address within the memory regions indicated in the external.ld file.  In this example, you might find a line in external.ld like this, which implies that firmware might possibly be trying to access memory in the LCR app:

`    ram_external_app_lcr(rwx) : org = 0xADB90000, len = 32k`

To determine if it's real or a false positive, edit this line of the external.ld file to change the LCR app's address to another range that is unused such as "org = 0xADFF0000" and rebuild firmware.  IF the address in the warning message changes to the new address range, then firmware really is trying to access code or data within that external app.  If the address in the warning message stays the same, then it's a false positive and can safely be ignored.  (Future updates to the python script will hopefully eliminate the bogus warnings.)

# Workflow to add a new app
- create a new subdir with your app name in firmware/applications/external, like firmware/applications/new_external_app
- create your empty hpp and cpp basic structure. It must contain a main.cpp and at least two other files, example:

**main.cpp:**
```
/*
 * Copyright (C) 2023 Bernd Herzog
 *
 * This file is part of PortaPack.
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2, or (at your option)
 * any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; see the file COPYING.  If not, write to
 * the Free Software Foundation, Inc., 51 Franklin Street,
 * Boston, MA 02110-1301, USA.
 */

#include "ui.hpp"
#include "ui_new_external_app.hpp"
#include "ui_navigation.hpp"
#include "external_app.hpp"

namespace ui::external_app::ui_new_external_app {
void initialize_app(ui::NavigationView& nav) {
    nav.push<NewExternalAppView>();
}
}  // namespace ui::external_app::ui_new_external_app

extern "C" {

__attribute__((section(".external_app.app_ui_new_external_app.application_information"), used)) application_information_t _application_information_ui_new_external_app = {
    /*.memory_location = */ (uint8_t*)0x00000000,
    /*.externalAppEntry = */ ui::external_app::ui_new_external_app::initialize_app,
    /*.header_version = */ CURRENT_HEADER_VERSION,
    /*.app_version = */ VERSION_MD5,
    /*.app_name = */ "NewExternalApp",
    /*.bitmap_data = */ {
        0x54,
        0x15,
        0x54,
        0x15,
        0xFF,
        0x7F,
        0xFC,
        0x1F,
        0xFF,
        0x7F,
        0xCC,
        0x19,
        0xAF,
        0x7A,
        0x6C,
        0x1B,
        0xEF,
        0x7B,
        0xEC,
        0x1B,
        0xFF,
        0x7F,
        0xFC,
        0x1F,
        0xFF,
        0x7F,
        0x54,
        0x15,
        0x54,
        0x15,
        0x00,
        0x00,
    },
    /*.icon_color = */ ui::Color::cyan().v,
    /*.menu_location = */ app_location_t::DEBUG,
    /*.desired_menu_position = */ -1,
    /*.m4_app_tag = portapack::spi_flash::image_tag_none */ {0, 0, 0, 0},
    /*.m4_app_offset = */ 0x00000000,  // will be filled at compile time
};
}
```

**new_external_app.hpp:**
```
/*
 * Copyright (C) 2015 Jared Boone, ShareBrained Technology, Inc.
 * Copyright (C) 2018 Furrtek
 *
 * This file is part of PortaPack.
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2, or (at your option)
 * any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; see the file COPYING.  If not, write to
 * the Free Software Foundation, Inc., 51 Franklin Street,
 * Boston, MA 02110-1301, USA.
 */

#ifndef __UI_NEW_EXTERNAL_APP_H__
#define __UI_NEW_EXTERNAL_APP_H__

namespace ui::external_app::new_external_app {

class NewExternalAppView : public View {
   public:
    NewExternalAppView(NavigationView& nav);

    void focus() override;

    std::string title() const override { return "NEwExternalApp"; };
    bool debug_dump_func();

   private:
    NavigationView& nav_;

    Text text_widget{
        {0 * 8, 19 * 8, 30 * 8, 16},
        ""};

    Button button_exit{
        {22 * 8, 34 * 8, 8 * 8, 32},
        "Exit"};
};

}  // namespace ui::external_app::new_external_app

#endif /*__UI_NEW_EXTERNAL_APP_H__*/
```

**new_external_app.cpp:**
```
/*
 * Copyright (C) 2015 Jared Boone, ShareBrained Technology, Inc.
 * Copyright (C) 2018 Furrtek
 *
 * This file is part of PortaPack.
 *
 * This program is free software; you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation; either version 2, or (at your option)
 * any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program; see the file COPYING.  If not, write to
 * the Free Software Foundation, Inc., 51 Franklin Street,
 * Boston, MA 02110-1301, USA.
 */

#include "ui_new_external_app.hpp"

namespace ui::external_app::new_external_app {

NewExternalAppView::NewExternalAppView(NavigationView& nav)
    : nav_{nav} {
    add_children({&dump_output,
                  &button_exit});

    button_exit.on_select = [this](Button&) {
        nav_.pop();
    };
}

void NewExternalAppView::focus() {
    button_exit.focus();
}

}  // namespace ui::external_app::new_external_app
```
- don't forget adjust header guard, class name, external namespace according to your new app name
- don't forget to adjust the /*.m4_app_tag = portapack::spi_flash::image_tag_none */ {0, 0, 0, 0}, line in main.cpp to use the needed baseband if ever. You can find the list in firmware/common/spi_image.hpp
- change bitmap icon, copy the one you want from firmware/applications/bitmap.hpp 
- if you used the example files, replace all occurrences of new_external_app by your new app name and NewExternalAppView by your new class name
- edit external.ld and add a new address line in the first board, incrementing the address. Example:

```ram_external_app_new_external_app (rwx) : org = 0xADDF0000, len = 32k"```
- still in external.ld, add a new external bloc in SECTION. Example:

.external_app_debug_pmem : ALIGN(4) SUBALIGN(4)
```
{
  KEEP(*(.external_app.app_debug_pmem.application_information));
  *(*ui*external_app*debug_pmem*);
} > ram_external_app_debug_pmem
```
- in external.cmake, add a block to EXTCPPSRC with your source, example:

```
# new_external_app
external/debug_pmem/main.cpp
external/debug_pmem/new_external_app.cpp
```
- in external.cmake, add a line with your app name in the EXTAPPLIST block, example:

```new_external_app```
- done, you can now build the firmware and your new external app will be built along with it
- flash the ppfw via the hackrf.app website or copy it to the sdcard and use the on device flasher

