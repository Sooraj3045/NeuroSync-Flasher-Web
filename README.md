# NPG Lite Flasher Web

Browser-based firmware flasher for the **Neuro PlayGround (NPG) Lite** (ESP32-C6). Originally created by [Upside Down Labs](https://upsidedownlabs.tech/) (`upsidedownlabs/NPG-Lite-Flasher-Web`); maintained/customized in this repository by `<your-name-or-handle>`.

![NPG Lite Flasher Web](./flasher_web.png)

## Features

- **Chords firmwares:** BLE, WiFi, and Serial builds of [Chords](https://github.com/upsidedownlabs/Chords-Arduino-Firmware) fetched from the latest release.
- **NPG Lite projects:** projects from the latest [NPG-Lite-Arduino-Firmware](https://github.com/upsidedownlabs/NPG-Lite-Arduino-Firmware) release with short descriptions and single or bulk download support.
- **Your own firmware:** add any `.bin` file using the **Add Firmware** button or by dragging it onto the page.
- **Saved in the browser:** downloaded and added firmwares are stored locally in the browser for future sessions.
- **Automatic flash address:** merged images default to `0x0` and app-only files default to `0x10000`.
- **Flash Complete Firmware:** write bootloader, partition table, and app together for a blank chip or a new partition scheme.
- **Live console:** shows step-by-step connection and flashing output.
- **Help on every section:** hover over or click the **i** button next to a section title for details.
- **Guided tour:** use the **Guide** button in the navbar to walk through the interface.
- **Responsive layout:** stacks panels into a single column and places the **Flash** bar at the bottom on small screens.

## Requirements

- An **NPG Lite** (ESP32-C6) board and a data-capable USB cable.
- A desktop browser supporting the Web Serial API:

| Browser | Supported |
| ------- | --------- |
| Chrome, Edge, Opera | Yes |
| Firefox | Yes, from version 151 |
| Safari | No |

Open the page over HTTPS or from `localhost`.

## How to Flash

1. Connect the NPG Lite to your computer using a data-capable USB cable.
2. Click **Connect Device** and select the board's serial port in the browser prompt.
3. Choose a firmware:
   - **Chords firmwares:** Chords BLE, Chords WiFi, or Chords Serial.
   - **NPG Lite projects:** select a project to download and choose it.
   - **Your firmwares:** select a `.bin` file you added.
4. Click **Flash Firmware** (**Flash** on small screens) and wait until it reaches 100% without unplugging the board.
5. If the board does not start the new firmware automatically, press **RESET** or unplug and replug the USB cable.

## Merged Images and Flash Complete Firmware

| File | Contents | Flash Address |
| ---- | -------- | ------------- |
| `*.merged.bin` | Bootloader, partition table, and app in one image | `0x0` |
| `*.ino.bin` | App only | `0x10000` |

Chords firmwares and NPG Lite projects are provided as merged images flashed as a single file. App-only files keep the existing bootloader and partition table when the partition scheme matches. For a blank chip or changed partition layout, enable **Flash Complete Firmware** and supply all three files:

| Part | Arduino IDE File | Flash Address |
| ---- | ---------------- | ------------- |
| Bootloader | `sketch.ino.bootloader.bin` | `0x0` |
| Partition table | `sketch.ino.partitions.bin` | `0x8000` |
| App | `sketch.ino.bin` | `0x10000` |

In Arduino IDE, **Sketch > Export Compiled Binary** generates these files in the sketch's `build` folder.

**Advanced Options** lets you adjust the flash address for a single file (disabled while **Flash Complete Firmware** is active, and locked at `0x0` for merged images). Using an incorrect address can prevent booting.

## Troubleshooting

| Problem | What to Try |
| ------- | ----------- |
| Board is not listed in serial ports | Use a data USB cable, try another port, and close other apps using the port (such as Arduino IDE Serial Monitor). |
| "Web Serial isn't supported" | Use Chrome, Edge, Opera, or Firefox 151+ on a desktop computer. |
| Connection fails or times out | Unplug and replug the board, then click **Connect Device** again. |
| Flashing finishes but nothing runs | Press **RESET** or reconnect the USB cable. |
| Firmware download fails | Check your connection or download the `.bin` from the GitHub release and add it via **Add Firmware**. |

## Development

Built with [Next.js](https://nextjs.org/), TypeScript, Tailwind CSS, and [esptool-js](https://github.com/espressif/esptool-js). Requires **Node.js 20.9+**.

```bash
git clone <your-repo-url>
cd NPG-Lite-Flasher-Web
npm install
npm run dev