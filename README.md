# LMIC Linear Motor IoT Controller

<!-- ditronix-project-overview -->
LMIC is an ESP8266-based DC linear-motor controller project with hardware monitoring and home-automation interfaces.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/lmic/) · [Code docs](https://docs.ditronix.net/code/LMIC-Linear-Motor-IoT-Controller/) · [GitHub Wiki](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/wiki) · [Board updates (GitHub Wiki)](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/wiki/Updates) · [Discussions](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Controller | ESP8266. |
| Motor drive | L6205 bridge driver with parallel output connections. |
| Monitoring | Hardware alert circuit and documented protection features. |
| Sensors | Optical input and I²C peripheral/display connections. |
| Power | Low-voltage DC input; follow the board revision limits. |
<!-- /ditronix-project-at-a-glance -->

LMIC is a DC Linear Motor IoT Controller, based on an ESP8266, with Hardware Safety Features.  This board is designed to interface any Home Automation System.



This board has now been moved to [WREN](https://github.com/DitroniX/WREN-Recliner-Linear-Motor-Controller-IoT-Home-Automation)

### Board
![Display-Type-B](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/blob/main/Datasheets%20and%20Information/LMIC%20ESP8266%20SDK%20v1%202211-105%20OLED%20-%201A%20HIGH.jpg?raw=true)


The board has three DC Linear Motor Outputs (all paralleled to the L6205 Dual DMOS Full Bridge Driver).

- Low voltage DC input (10-32V), is fed via the terminal block (not populated), or you may optionally solder the power supply cable tails directly to the PCB.
- On-board 3V3 Buck Regulator
- Solar Panel Tracking may be used using the OPTO input.
- Hardware Safety Circuit.
- Power for the board may be provided via the Micro USB (for flashing, debugging etc.).  

An OPTO sensor input is provided for Solar Tracking, so you may connect a daylight sensor such as the a 3DU5C, TSL257 or GL5528.  This could be mounted on the SDK or wired remotely. OPTO not included.

An I2C 2.54mm header is provided in the middle of the board, which will allow an OLED display (such as a SSD1306 I2C), to be directly mounted / connected on the board.  OLED not included.

### Beta Board
![Display-Type-B](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/blob/main/Datasheets%20and%20Information/LMIC%20ESP8266%20SDK%20v1%202211-105%20OLED%20-%20LMIC.jpg?raw=true)

**Principle Safety Requirements**

Linear motors have an incredible torque and with the added extremes of weather or possible jams, the DC motor driver (ST L6205 DMOS dual full bridge IC), safety features are fed into a hardware safety circuit.

- Protection from over current, such as jamming
- Protection from over temperature, with Thermal Shutdown
- Protection from Cross Conduction
- Under Voltage Lockout
- Robust DC Driver(s)
- Plug in an external I2C temperature sensor for separate measuring ambient temperature
- The dedicated hardware safety circuit included on the board sets a flag to a GPIO, on an alert trip. From this alert signal you can then action as needed – ideally STOP!

####  **Solar Tracking**

Beta Board
![Display-Type-B](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/blob/main/Datasheets%20and%20Information/LMIC%20Solar%20Panel%20Tasmota%20Test%20-%20Box.jpg?raw=true)

####  Beta Test Setup - which could be used on buildings and boats.
![Display-Type-B](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/blob/main/Datasheets%20and%20Information/LMIC%20Solar%20Panel%20Tasmota%20Test%20-%20Overview.jpg?raw=true)

In controlling Solar Panels, a nice to have feature is not only integration into the Home Automation system, but also to maximise the sunlight light and protect from high winds. This in in effect Solar Tracking.

1) With sunlight, one could obviously measure the panel outputs but in your have a number of panel strings, then this may not be totally reliable. A solution was to add a photo transistor or diode input, into the controller.

Solar tracking works OK with the single photo diode. It would be good to average more but how far does one go. Either way, a time period needs to be added in between (dwell), so that the panels do not constantly move back and forth – stressing the linear motors unnecessarily. Some hysteresis could ideally be included in the code. All part of experimenting.

2) Controlling the panels and safely lowering in high winds, at night or other scenarios, can be via the Home Automation system and coupled with a weather station anemometer (for example), ticks the box.

**LMIC 'What Is In The Shipping Box'**
![Display-Type-B](https://ditronix.net/wp-content/uploads/2023/01/LMIC-ESP8266-In-The-Box-scaled.jpg?raw=true)


All test code is OPEN SOURCE and although is is not intended for real world use, it may be freely used, or modified as needed.  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

## **Purchase**

Check the DitroniX website for LMIC boards, kit options and compatible accessories. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://github.com/DitroniX/LMIC-Linear-Motor-IoT-Controller/wiki) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>
