# Raspberry Pi Compute Module 5

"The power of Raspberry Pi 5 in a compact form factor for deeply embedded applications" [(CM5 website)](https://www.raspberrypi.com/products/compute-module-5/?variant=cm5-104032).

By default SPIRIT proposes the 4GB RAM, 64GB eMMC version of the CM. It is possible to use a different CM5 variant (for example to increase the RAM to 16GB).

*We are aware of the fact that this is not the most efficient choice, an upgrade will probably happen after the 1st prototype is produced*

# EDA

For schematics, PCB layout etc. the newest major release of KiCad is used.

All EDA files are available through this repository (see the 'EDA-kicad' folder). The best way to view them is to clone the repo to your machine and use KiCad to open the project file 'cm5-carrier.kicad_pro'.

# Carrier PCB (motherboard)

This is the **only custom electronic component** in this project (apart from the chassis).

It interfaces between the Compute Module and the rest of the electronics.

# Touchscreen

~[RK055HDMIPI4MA0](https://www.digikey.com/en/products/detail/nxp-usa-inc/RK055HDMIPI4MA0/16274141)~

[TOP055FHDTOOCTP01](https://github.com/Engineer162/MIPI-to-BTB-40-pin-AMOLED/tree/main/TOP055FHDTOOCTP01/Datasheet)

1920x1080 AMOLED 60Hz

# Replaceable Battery

[LP685077JU](https://www.digikey.com/en/products/detail/jauch-quartz/LP685077JU-PCM-2-WIRES-70MM/20993378)

Can be completely disconnected by the user using a physical switch.

The battery is mounted such that it can be easily uninstalled for replacing or privacy reasons. The user is free to swap the battery for any compatible model.
It is also possible to run the phone without a battery, or using an external one
if you attach long enough wires.

An added benefit is that the user can easily replace an empty battery for a charged one - effectively eliminating the need to wait for the phone to charge. An external battery charger can also be used for unmounted batteries.

# Camera

SPIRIT is compatible with [Arducam](https://www.arducam.com/) cameras e.g. the [64 MP Hawkeye](https://www.arducam.com/64mp-ultra-high-res-camera-raspberry-pi/) or the more affordable [16 MP Autofocus](https://www.arducam.com/16mp-autofocus-camera-for-raspberry-pi/).

The camera module can be completely powered off by the user using a physical switch.

Below are the stats for the Hawkeye:

| Name    | Sensor Resolution  | Zoom | Field Of View |
|---------|-----------------|-----|---------------|
|Pi Hawk-eye| 64MP (9152 x 6944 pixels) |  10x (digital) | 84 degrees |

Sensor: 1/1.7" stacked CMOS image sensor, 0.8 μm pixel size Lens: f/1.8 aperture, 8 cm–∞ focal range, motorised focusing Max Resolution: 9152×6944 stills; 1080p 30 fps video

For more details see the [product page](https://www.arducam.com/64mp-ultra-high-res-camera-raspberry-pi/)

*(For now there is only one camera for simplicity and cost reduction)*

# GSM, GPS Module

~~[EC25VFA-512-STD](https://www.digikey.com/en/products/detail/quectel/EC25VFA-512-STD/13278151)~~ (old option)

[EG25GGB-256-SGNS](https://www.digikey.pl/en/products/detail/quectel/EG25GGB-256-SGNS/21272668)

Can be completely powered off by the user using a physical switch. The EG25 is also used by the [PinePhone](https://pine64.org/devices/pinephone/) project.

# Speakers

2 x [CMR-15062S-67](https://www.digikey.com/en/products/detail/cui-devices/CMR-15062S-67/9561156)

The speaker system consists of a pair of speakers mounted symmetrically facing upwards.

# Biometric Module

[100018754](https://www.digikey.com/en/products/detail/fingerprint-cards-ab/100018754/11480144?s=N4IgjCBcpgnAHLKoDGUBmBDANgZwKYA0IA9lANogAMIAugL7EC0ATMiGpAC4BOArkVIUQAVjqMQTAGztOvAcTKRKAZhDE2DCW2Uh0ASwB2Ac3w8ADjyNdxQA)

The fingerprint scanner is located on the back of the phone and has a sensing
area of 8x8mm. It is rated for 10 million finger placements and can store up to
50 templates.

False acceptance rate: 1/500k (per finger)
False rejection rate: 1.4-3.5 %

# USB C 3.0

[CX90MW9-24P1](https://www.digikey.de/en/products/detail/hirose-electric-co-ltd/CX90MW9-24P1/22607398?s=N4IgTCBcDaIMIA0CcAGAsgdSQWjAFgAUBGEAXQF8g)

The connector offers ingress protection and support for USB 4.0. (RPi CM5 is limited to 3.0). 

# Headphone Jack

[SJ2-35894B-SMT-TR](https://www.digikey.com/en/products/detail/same-sky-formerly-cui-devices/SJ2-35894B-SMT-TR/6619568)

This phone has a TRRS headphone jack. This way the user can decide between wireless or wired.

# Microphone

[SPH0645LM4H-B](https://www.digikey.com/en/products/detail/knowles/SPH0645LM4H-B/5332440)

Can be completely powered off by the user using a physical switch.
Omnidirectional with a theorethical frequency range 20 Hz - 10 kHz.
Sensitivity: -26dB ±3dB @ 94dB SPL.
Digital output (I2S)

# Buttons

[TL3330AF260QG](https://www.digikey.com/en/products/detail/e-switch/TL3330AF260QG/1426836)

The power, volume and programmable buttons are identical, rectangular, tactile switches with a life
expectancy of 30k cycles.

The Programmable Button's function can be customized by the user. For example, it can be used for quick
launching an app, instantly dialing a saved contact, toggling sound settings (silent, vibrate, sound) etc.
The list of potential use cases is very long.
One of them could be enabling small children or elderly people to instantly call for example a parent,
or supervisor in case of emergency. Another could be to immediately launch the camera app to quickly capture a moment.

# Privacy Switches

[CHP-041TB](https://www.digikey.com/en/products/detail/nidec-components-corporation/CHP-041TB/948329)

SPIRIT has 4 physical switches that cut off the power lines to specific modules
ensuring they are 100% inactive and not drawing power. Notice, you can also
completely disconnect the battery. This is a very useful
feature for people who want to have direct control over the hardware and want to
protect their privacy without having to trust software.

| Switch Number | Module |
|----------------|-----------|
| 1| Microphone|
| 2|GPS/GSM EC25 chip |
| 3|Camera |
| 4|Battery |

*will possibly add a SIM card switch*

# Flashlight

[LXML-PWC1-0100](https://www.digikey.com/en/products/detail/lumileds/LXML-PWC1-0100/3961144)

1W 3V white, cool LED.

Toggling on/off can be binded to the programmable button.

# Chassis

### Alluminium

*coming soon*

### 3D printable

> work in progress, see https://github.com/V3lectronics/SPIRIT/issues/13

### Tempered Steel

*coming soon*
