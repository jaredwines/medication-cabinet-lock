# Medication Cabinet Lock

An educational Arduino-based embedded systems prototype written in C++ to demonstrate controlled access to a medication cabinet and improve privacy. It is not a certified medication safe or a substitute for secure medication storage.

## How It Works

The prototype accepts access requests through four interfaces: a keypad, RFID card reader, infrared receiver, and Bluetooth serial input from an application. The firmware processes inputs, displays status on an LCD, and controls the lock actuator.

![Original medication cabinet lock flowchart](https://gdurl.com/Iu6Y)

## Repository Structure

| Source | Responsibility |
| --- | --- |
| [`src/medication_cabinet_lock/`](src/medication_cabinet_lock/) | Arduino sketch and embedded control logic |
| [`LICENSE`](LICENSE) | Project license |

## Hardware and Installation

The original project describes an Arduino board, infrared receiver, RFID reader, keypad, LCD screen, 12 V power source, and breadboard. The sketch depends on Arduino-compatible keypad, infrared, RFID and LCD libraries and the SPI and Wire interfaces. Exact compatible board and library versions, wiring, power-supply suitability and deployment procedures have not been verified.

## Schematics

![Original medication cabinet lock schematics](https://gdurl.com/W8Ev)

## Picture of Medication Cabinet Lock

![Original medication cabinet lock prototype](https://gdurl.com/OONH)

## Limitations and Safety

This is a prototype. The firmware contains hard-coded access values and does not establish production-grade authentication, secure credential storage or verified physical protection. Do not rely on this device to prevent unauthorized access to medication or to provide child-resistant storage. The historical Bluetooth application is described in the original README but is not included in this repository.

## Validation Status

The documented input interfaces and dependencies were reviewed against the Arduino sketch. Hardware operation, electrical safety, security, compilation and compatibility with current libraries were not tested. The original diagram and photograph references have been preserved; external availability was not verified.

## Contributors

[Cynthia Valdovinos](https://github.com/CynthiaIreri)

## License

See [LICENSE](LICENSE).
