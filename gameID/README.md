<img src="../images/dsdemo.JPG"><br />
<img src="../images/3ds.JPG"><br />

## gameID devices currently supported
| **Device**    | Supported | Notes |
| ------------- | ------------- |------------- |
|PS1Digital | yes, confirmed first hand | |
|N64Digital | yes, confirmed first hand | |
|RetroGEM N64 | yes | |
|RetroGEM PS1 | yes | |
| MemCardPro 2 | yes, for GameCube, PS1, & PS2 | MemCardPro 2.0+ firmware requires https instead of http |
| Fenrir ?| | |
| more on the way... |  

### LED activity
| **Color**    | Blinking | On | Notes |
| ------------- | ------------- |------------- |------------- |
| 🟠| | Wifi not connected | After 2 minutes of unsuccessfully connecting, "DonutShop_Setup" Wifi AP will reappear to help with reconnection. |
| 🔵| WiFi active, querying gameID addresses| Longer blinks represent an unsuccessful query of gameID address. Usually a powered off console in the list.| After initial power, no BLUE light means WiFi not found. |
| 🟢| 1 second blink is gameID match found and SVS profile being sent to RT4K | |  | 
| 🔴| | Power| No way to control as it's hardwired in. May just need to cover with tape. |

## Flashing 
1. Open the [Donut Dongle gameID Firmware Installer](https://svirant.github.io/DonutDongle/install/) in Brave/Chrome/Edge.
2. Once complete, reconnect the USB cable of the device and continue **Setup** below...
3. If you get an error, try the Alternative Flashing steps at the bottom of the page.

## Setup
1. Upon reconnecting the USB cable, your board should **Successfully boot DonutShop** and leave you with an ORANGE led.
2. With your computer or smartphone, join the broadcasted ```DonutShop_Setup``` WiFi to connect it to your home network.
    - You can now also change the default "donutshop" hostname.
    - ONLY "a-z", "0-9", and "-" (hyphen) characters are allowed.
    - mDNS will broadcast *hostname*.local automatically as a bonus.
3. Follow the instructions listed and once complete, you should see a BLUE led (Nano only) indicating it's connected to WiFi and looking for addresses to connect to. If the BLUE led does not show, press the RST button one time.
    - For XIAO, re-connect the usb-c once more and ORANGE led activity should indicate it's connected.
4. You should now be able to visit http://donutshop.local to confirm WiFi connectivity.
    -  If .local mDNS resolution does not work on your Network, check your DHCP server to find the FQDN or IP assigned.
    -  Usually http://donutshop/ or http://IP-ADDRESS/ will work as well.
    -  DonutShop only sets the hostname. Your Router/DHCP/DNS server is responsible for any suffix added. ex: http://donutshop.lan/
5. Disconnect the Nano/XIAO and connect it to the OTG adapter. Connect the OTG assembly to the RetroTink and everything should power on.
6. Reconfirm http connectivity to Donutshop and refresh the page after the RetroTink has fully booted.
7. For all updates you can visit the "Firmware Update" section in Settings to "Check for Updates" and auto update to the latest.
8. There is also a manual update section where you can apply any version's _update .bin file. Updating manually with the _full version will not work.
   
## General Setup

For Consoles, quickest if IP address is used versus Domain address:
  - Ex: http://10.0.1.10/gameid vs http://ps1digital.local/gameid 

If you have multiple consoles on when DonutShop is booting, the console furthest down the list wins. If more than 2 consoles are active when one is powered off, the console that was on prior takes over. (Order is remembered.)<br>

## Adding gameIDs, Consoles, and other Options

The Web UI allows you to live update the Consoles and gameID table. You no longer have to reflash for changes. You can also now import and export your config if anything were to happen and you need to rebuild.

## WiFi setup
**ONLY** compatible with **2.4GHz** WiFi APs. Configured during initial setup process. If you need to change SSID or password, the "DonutShop_Setup" AP will reappear after 2 minutes of not being able to connect.

## New IR Remote Control functionality
When using the optional IR Receiver, the IR reception of the RT4K can be been greatly enhanced. You can think of it as an IR repeater, but instead talks to the RT4K via Serial for solid communication. Since the Donut Dongle is in the middle, other remote features can be added such as:
- **Alternate SVS Profile Banks**: Have you ever wanted to add CRT effects to all your existing SVS profiles? Or have all your profiles output at 1080p instead of 4K? With this feature, you can create up to nine alternate banks of SVS profiles and switch between them using your remote. Automatic profile switching continues to work normally, but loads profiles from the selected bank instead.

  Press **SAFE twice + profile button 1–9** to activate the corresponding bank. For example, instead of `S1_SNES.rt4` loading, `S1001_SNES.rt4` will load when Bank 1 is active.

  Here are some examples of the naming pattern used for each bank:

  - SAFE ×2 + 1 = `S1001_SNES-CRT.rt4`
  - SAFE ×2 + 2 = `S2001_SNES-1080p.rt4`
  - SAFE ×2 + 3 = `S3001_SNES-Zoomed.rt4`
  - SAFE ×2 + 4 = `S4001_SNES.rt4`
  - SAFE ×2 + 5 = `S5001_SNES.rt4`
  - SAFE ×2 + 6 = `S6001_SNES.rt4`
  - SAFE ×2 + 7 = `S7001_SNES.rt4`
  - SAFE ×2 + 8 = `S8001_SNES.rt4`
  - SAFE ×2 + 9 = `S9001_SNES.rt4`

  The first digit represents the bank number, while the last three digits represent the original SVS profile number. For example, with Bank 2 active:

  - `S1_SNES.rt4` → `S2001_SNES-1080p.rt4`
  - `S2_Genesis.rt4` → `S2002_Genesis-1080p.rt4`
  - `S100_NES.rt4` → `S2100_NES-1080p.rt4`

  The descriptive name following the underscore can be anything you like. Only the numbering pattern before the underscore matters. It's up to you to create these alternate banks of profiles on your SD card.

  To deactivate the alternate bank and return to your regular SVS profiles, press **SAFE twice + profile button 10, 11, or 12**.

 - SAFE button once + profile button 1 - 12 loads profiles of your choosing. Configured in the Settings → Extra Remote Button Profiles section of WebCtl.
  
 - Normally, if you power on your console before waking the RT4K, the RT4K will have not seen the profile change. Using the remote's POWER button, in this configuration, will wake the RT4K "and" resend the profile after it's finished waking.

 - AUX8 button + Power button power cycles your TV. (TV Control must be configured in Settings → Options)

 - AUX8 pressed twice, manually enter a SVS profile to load with the profile buttons using 1 - 9 and 10,11,12 buttons for 0. Must use 3 digits. Ex: 001 = 1, 010 = 10, etc

 - AUX8 pressed 3x will perform the standard AUX8 action

 - AUX5 will load the previous profile. Repeated presses will switch back/forth the last 2 profiles. Great for A/B comparisons.
 
 - SAFE button once + AUX5 takes an input source screenshot. (small file)
 
 - SAFE button once + AUX6 takes an output scaled screenshot. (large file)
 
 - MT-ViKI 8 Port HDMI switch's inputs can be changed. Enabled in Settings → IR Receiver Options.
    - AUX7 + button 1-8 for inputs 1-8 on Port1 (SVS profiles 1 - 8)
    - AUX8 + button 1-8 for inputs 1-8 on Port2 (SVS profiles 101 - 108)

 - TESmart 16x1 HDMI switch's inputs can changed. Enabled in Settings → IR Receiver Options.
    - AUX7 + button 1-12 for inputs 1-12, aux1-4 for inputs 13-16 on Port1 (SVS profiles 1 - 16)
    - AUX8 + button 1-12 for inputs 1-12, aux1-4 for inputs 13-16 on Port2 (SVS profiles 101 - 116)


## [Advanced] Programming the Arduino Nano ESP32 with custom .ino changes
I recommend the [Official Arduino IDE and guide](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started-ide-v2/) if you're unfamiliar with Arduinos. All .ino files used for programming are listed above. The following Libraries will also need to be added in order to Compile successfully.<br />
- **Add Additional Boards**
  - In the Arduino IDE open up "Settings", find the section "Additional boards manager URLs:"
  - Add in: https://espressif.github.io/arduino-esp32/package_esp32_index.json and select "OK"
1. First, you must have completed the steps shown in the "Flashing" section above at least once before continuing.
2. "Double click" the RST button right after connecting to your PC/Mac to put into "recovery mode". You'll see a GREEN led strobe if successful.
3. Open up Donut_Dongle_gameID.ino in the Arduino IDE to make your custom changes.
4. Under the "Tools" menu, make sure...
- Board - "esp32" -> "Arduino Nano ESP32" is selected. DO NOT select "Arduino ESP32 Boards" -> "Arduino Nano ESP32"
- Port - The listed "Serial" port is chosen, not dfu one.
    - If Donut_Shop is currently running, you should also see a "DonutShop" Network Port that connects via WiFi.
- Core Debug Level - "None"
- Partition Scheme - "With SPIFFS partition (advanced)" is chosen
- Pin Numbering - "By Arduino pin (default)"
- USB Mode - "Debug mode (Hardware CDC)" / **Important that this is selected!**
5. To flash the changes, select "Sketch" -> "Upload"


## Alternative Flashing Steps
1. Open [ESP Tool](https://espressif.github.io/esptool-js/) in Chrome, Brave, or Edge
2. Connect your Arduino Nano ESP32 via USB directly to your PC or Mac (not through a usb-hub) and double click the Nano's RST button immediately following to enter **recovery mode** (a GREEN led will strobe when successful)
3. Clicking **Connect** opens up a selection menu and you should see something like (depending on OS and Nano brand) Nano ESP32 or TinyUSB
4. With the **Connect menu** still open, single click the Nano button once more and quickly select the new device named USB JTAG; click **Connect**
    - If it disappears, click the Nano button again for it to return. Be faster this time! ;)
    - If you get errors going forward, try changing to a lower Baudrate
5. Click **Erase Flash** to format your device (required for LittleFS)
6. Download the latest files from the Github Releases section.
7. Set Flash Address to **0x0** and Choose the file ```Donut_Dongle_gameID_vX.X.X_full.bin```
8. Click **Add File**, set the next Flash Address to **0xF70000**, Choose ```nora_recovery.bin```
9. Click **Program**
10. Once complete, reconnect the USB cable of the device and continue **Setup** below...
