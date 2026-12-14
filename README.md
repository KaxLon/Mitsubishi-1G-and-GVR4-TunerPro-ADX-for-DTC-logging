<img width="800" height="1019" alt="logger_connect" src="https://github.com/user-attachments/assets/1e13b787-4001-4f4f-9dad-fb444730d920" />
<img width="1024" height="768" alt="1G Logger Kabel" src="https://github.com/user-attachments/assets/cd931204-a528-4c5c-8615-5dc2b458c65d" />
# Mitsubishi-1G-and-GVR4-TunerPro-ADX-for-DTC-logging
Mitsubishi 1G and GVR4 TunerPro ADX for DTC logging and clearing check engine codes

[README.md](https://github.com/user-attachments/files/36342144/README.md)
# DSM & GVR4 Datalogging Definition (.ADX) for TunerPro RT

A public domain ADX (Acquisition Data Definition) file for **TunerPro RT**, tailored for 1G DSM vehicles and Mitsubishi Galant VR-4 (GVR4). This definition enables real-time monitoring and datalogging of engine parameters via the ALDL/OBD1 interface.

## 🚗 Supported Vehicles (Compatibility)

This definition uses the standard 1952 baud Mitsubishi/DSM ALDL protocol and is compatible with:

* **1G DSM (1990–1994):** Mitsubishi Eclipse, Eagle Talon, Plymouth Laser (4G63 / 4G63T)
* **Mitsubishi Galant VR-4 (GVR4):** 1991–1992 (USDM) / 1987–1992 (JDM) (4G63T)

*(Note: Requires an ALDL/OBD1-compatible ECU and a custom or commercial RS232/USB ALDL interface cable).*

## 🔌 DIY Cable Wiring & ALDL Pinout

1G DSM and GVR4 vehicles use a 12-pin OBD1/ALDL diagnostic connector located next to the interior fuse box under the dashboard. To communicate with the ECU via a standard RS232 (DB9 Female) or USB-to-Serial adapter, only three pins on the vehicle's ALDL port are used (**Pin 1**, **Pin 10**, and **Pin 12**).

### DIY RS232 (DB9) to ALDL Schematic

![DIY RS232 to ALDL Wiring Diagram](images/wiring-diagram.png)

```text
  RS232 (DB9 Female)                                      12-Pin ALDL Port
  ------------------                                      ----------------
                        1N914 Diode
  Pin 3 (TX / XMIT) -------|<|-------+-------------------- Pin 1 (DATA)
                                     |
  Pin 2 (RX / REC) ------------------+
                                     |
                                   [10kΩ] Resistor
                                     |
  Pin 5 (GND) -----------------------+---------+---------- Pin 12 (GND)
                                               |
                                               +---------- Pin 10 (DIAG)
```

#### Required Components & Connections:
* **Diode (`1N914` or `1N4148`):** Connect between **DB9 Pin 3 (TX)** and **ALDL Pin 1 (DATA)** with the cathode band (black stripe) facing DB9 Pin 3.
* **Data Receive (`RX`):** Connect **DB9 Pin 2 (RX)** directly to the **ALDL Pin 1 (DATA)** junction.
* **Pull-down Resistor (`10kΩ`):** Connect between the **ALDL Pin 1 (DATA)** line and **DB9 Pin 5 (GND)**.
* **Diagnostic Mode Jumper:** Bridge **ALDL Pin 10 (DIAG)** and **ALDL Pin 12 (GND)** together, and connect both to **DB9 Pin 5 (GND)**.

### Vehicle ALDL Connector Reference

![ALDL Port Connection Next to Fuse Box](images/aldl-port.jpg)

| ALDL Pin | Function | DB9 Female Pin | Notes |
| :---: | :--- | :---: | :--- |
| **1** | **ECU Serial Data** | Pin 2 & Pin 3 | Top corner pin next to fuse box; carries bidirectional serial data |
| **10** | **Diagnostic Mode Select** | Pin 5 (GND) | Bridged to Pin 12 to enable ECU diagnostic/logging mode |
| **12** | **Chassis / Signal Ground** | Pin 5 (GND) | Bottom corner pin; common ground reference |

## 📋 Features & Views

The definition file is configured for communication at **1952 baud** and includes the following pre-configured interfaces:

* **DSM Dash (Dashboard):** An instrument cluster view featuring 7 primary gauges for quick monitoring (Engine RPM, Battery Voltage, Timing Advance, Knock Count, Throttle Position/TPS, Injector Pulse Width/IPW, and Air Flow Meter/AFM).
* **DSM View (List View):** A categorized list divided into **Fuel**, **Air**, and **Misc** for detailed readings of all 19 sensor values.
* **Monitors (Graphs):** Two pre-configured real-time strip charts:
  * *Basic Monitor Upper:* Intake Air Temperature (IAT °F) and Engine Coolant Temperature (ECT °F).
  * *Basic Monitor Lower:* Engine RPM and Throttle Position (TPS %).

## 📊 Logged Parameters & Commands

The file sequentially polls the ECU via `baseMacro` using 1-byte request packets (with a 50 ms listen timeout).

| Parameter | Description | Unit | Hex Command | Formula / Lookup |
| :--- | :--- | :--- | :--- | :--- |
| **TIMADV** | Timing Advance | Deg | `0x06` | `X - 10` |
| **ECT** | Engine Coolant Temperature | °C / °F | `0x07` | 256-step lookup table (`ECT Lookup`) |
| **FTL** | Fuel Trim Low | % | `0x0C` | `0.78 * X` |
| **FTM** | Fuel Trim Middle | % | `0x0D` | `0.78 * X` |
| **FTH** | Fuel Trim High | % | `0x0E` | `0.78 * X` |
| **O2TRIM** | O2 Fuel Trim Feedback | % | `0x0F` | `0.78 * X` |
| **EGRT** | Exhaust Gas Recirculation Temp | °F | `0x12` | `-2.7 * X + 597.7` |
| **O2** | O2 Sensor Voltage | Volts | `0x13` | `0.0195 * X` |
| **BAT** | Battery Voltage | Volts | `0x14` | `0.0733 * X` |
| **BARO** | Barometric Pressure | Bar | `0x15` | `0.00486 * X` |
| **ISC** | Idle Speed Controller | Steps | `0x16` | `X` |
| **TPS** | Throttle Position | % | `0x17` | `100 * X / 255` |
| **AFM** | Air Flow Meter | Hz | `0x1A` | `6.29 * X` |
| **ACC** | Acceleration Enrichment | % | `0x1D` | `100 * X / 255` |
| **RPM** | Engine RPM | RPM | `0x21` | `31.25 * X` |
| **KNOCK** | Knock Count | Count | `0x26` | `X` |
| **IPW** | Injector Pulse Width | ms | `0x29` | `0.256 * X` |
| **VOL** | Air Volume | Raw | `0x2C` | `X` |
| **IAT** | Intake Air Temperature | °C / °F | `0x3A` | 256-step lookup table (`IAT Lookup`) |

## 🚀 Installation & Usage

1. Download and install [TunerPro RT](https://tunerpro.net).
2. Download the `.adx` file from this repository.
3. Open TunerPro RT, navigate to **Acquisition** -> **Load Definition File...**, and select the downloaded `.adx` file.
4. Connect your diagnostic cable (ALDL to RS232/USB) between your computer and the vehicle's 12-pin diagnostic port.
5. Ensure the correct COM port is selected under **Tools** -> **Preferences** -> **Data Acq. / Emulation**.
6. Turn the ignition key to the **ON** position (or start the engine) and click the **Connect** icon (the blue double-arrow button in the toolbar).

## 📄 License & Credits

* **Original Author:** Kim Hulkkonen aka KaxLon (`info@kaxlon.com`) – *Version 0.7 (2015-05-05)*
* **License:** Public Domain – Free to use, distribute, and modify.
