# Bruce Smoochie: ESP32-S3 Wireless Security Research Deck
Bruce Smoochie is a portable wireless security research and education project built around an ESP32-S3. The documented build combines the ESP32-S3 Wi-Fi and Bluetooth with external CC1101, nRF24L01, PN532, infrared, and GPS modules.
![Bruce Smoochie ESP32-S3 handheld device in its enclosure](images/Bruce%20with%20white%20case.png)
The project is intended for authorized testing, classroom demonstrations, and controlled lab research. This repository currently publishes hardware documentation, photographs, and prebuilt firmware artifacts.
> **Firmware status:** The `firmware/` directory contains prebuilt files. Firmware source code and a reproducible build procedure are not currently included in this repository. Check the target hardware and firmware provenance before flashing a file.
## Project files
| Path | Contents |
|---|---|
| [`hardware/pinout/`](hardware/pinout/) | ESP32-S3 GPIO assignments and module wiring notes |
| [`hardware/schematics/`](hardware/schematics/) | Wiring schematic image |
| [`hardware/bill_of_materials/`](hardware/bill_of_materials/) | Bill of materials spreadsheet |
| [`firmware/`](firmware/) | Prebuilt firmware artifacts |
| [`images/`](images/) | Build and module photographs |
| [`docs/`](docs/) | Project report and presentation |
## Documented components
The current hardware notes cover an ESP32-S3 WROOM-1 N16R8 module, a 1.47-inch ST7789 display, CC1101 Sub-GHz transceiver, nRF24L01+PA/LNA module, PN532 NFC/RFID reader, NEO-6M GPS receiver, and infrared transmitter and receiver. See the [pinout](hardware/pinout/README.md), [schematic](hardware/schematics/), and [bill of materials](hardware/bill_of_materials/) for the published wiring and parts information.
Published specifications have not yet been reconciled across all hardware files. Confirm the exact battery capacity, power arrangement, and bus wiring against the physical build before using the figures for a replica.
## Build overview
1. Review the bill of materials and confirm the module variants you have.
2. Read the pinout and schematic before wiring the modules.
3. Check the power connections and voltage requirements for each module before connecting it to the ESP32-S3.
4. Use firmware only when you have confirmed that the file matches your board revision. The repository does not yet provide source-based build or flashing instructions.
The files are shared as project references; they are not a substitute for checking component datasheets and the actual board before applying power.
## Contributing
Contributions that improve the documentation, verify a hardware detail, add reproducible design files, or clarify firmware provenance are welcome. Please open an issue before making a large change, then submit a pull request with the hardware revision and evidence for any new measurements or compatibility claims. See [CONTRIBUTING.md](CONTRIBUTING.md).
## Safety and authorized use
Use the device only on networks, radios, tags, and equipment that you own or have explicit permission to test. Follow applicable radio, privacy, and interception laws. Do not use it to access, capture, or replay third-party communications without authorization.
## License and upstream work
Original repository materials are distributed under the license in [`LICENSE`](LICENSE). The firmware is based on the [Bruce firmware project](https://github.com/pr3y/Bruce). Review its license and notices before redistributing or modifying firmware artifacts. The current
