# Wristglider Wiki

## Installation
Installation must be done on the handheld device (mobile phone, tablet) that is paired with the smartwatch. For Android Wear 2.0+ watches, one must also install the app on the watch by using the on-watch Playstore.

## Settings
Settings are accessible on the handheld device. Changing a setting will immediately affect the behavior of the smartwatch app.

## Logfile
- The Logger can be started and stopped via doubleclick on the clock field.
- After the logger is stopped, the .igc log is finalized. To transfer it to the handheld device, the Wristglider app on the handheld must be opened. The logs can then be found in a "Wristglider"-folder on the external storage of the handheld.
- The .igc log is not validated, i.e. will not be accepted by platforms like XContest. If you need that, just run an additional app like SeeYou Recorder on the handheld. This will not increase battery drain, since then both apps access the same GPS sensor.

## External Vario Support (experimental)
An external vario using LK8EX1 protocol and PTAS1 NMEA standard can be connected via bluetooth. After connection, a visual climb rate will appear.

## AGL support
Double tap on altitude will switch between AGL and ASL. AGL can be reset by triple tap. AGL will use baro altitude if a vario is connected.