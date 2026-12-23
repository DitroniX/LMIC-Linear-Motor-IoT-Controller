**Arduino IDE board** · Choose the profile matching your ESP8266 board. For a D1 mini, select **LOLIN(WEMOS) D1 R2 & mini**. Open the example sketch and select the connected port.

<!-- ditronix-code-index -->
## Example index

Read the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **LMIC Linear Motor Actuator Controller**. The available folders include `LMIC-1_Test_Code_Tasmota`. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/lmic/) · [GitHub Wiki](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/wiki/Updates) · [Discussions](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/discussions)
<!-- /ditronix-guide-links -->

### Getting started

| Example or folder | What it provides |
| --- | --- |
| [LMIC-1 Test Code Bring Up Hardware Test](LMIC-1_Test_Code_Bring_Up_Hardware_Test/) | Check basic board initialization, pin assignments and serial output before testing individual peripherals. |

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [LMIC-1 Test Code I2C Scanner](LMIC-1_Test_Code_I2C_Scanner/) | List addresses that acknowledge on the I²C bus. |
| [LMIC-1 Test Code Motor Test](LMIC-1_Test_Code_Motor_Test/) | Exercise the motor output in a controlled bench setup. |
| [LMIC-1 Test Code Status LED](LMIC-1_Test_Code_Status_LED/) | Exercise the named onboard indicator LED. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [LMIC-1 Test Code OLED](LMIC-1_Test_Code_OLED/) | Exercise the OLED display and verify the output shown. |

### Integrations and applications

| Example or folder | What it provides |
| --- | --- |
| [LMIC-1 Test Code Tasmota](LMIC-1_Test_Code_Tasmota/) | Tasmota example files for this board. |
<!-- /ditronix-code-index -->

**LMIC ESP8266 Linear Motor IoT Controller**

------------

This folder contains LMIC Example Source Code.

  Remember!
  - Set the BOARD to ESP8266 DEV Module (Wemos D1 or similar).
  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash.  It will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Code documentation](https://ditronix.github.io/code/LMIC-Linear-Motor-IoT-Controller/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── LMIC-1_Test_Code_Bring_Up_Hardware_Test/
├── LMIC-1_Test_Code_I2C_Scanner/
├── LMIC-1_Test_Code_Motor_Test/
├── LMIC-1_Test_Code_OLED/
├── LMIC-1_Test_Code_Status_LED/
├── LMIC-1_Test_Code_Tasmota/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── LMIC-1_Test_Code_Bring_Up_Hardware_Test/
├── LMIC-1_Test_Code_I2C_Scanner/
├── LMIC-1_Test_Code_Motor_Test/
├── LMIC-1_Test_Code_OLED/
├── LMIC-1_Test_Code_Status_LED/
├── LMIC-1_Test_Code_Tasmota/
```
