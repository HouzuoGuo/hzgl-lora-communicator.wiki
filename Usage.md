# Usage

Install a charged 3.7V 18650 battery cell, or plug the board into a USB power
supply.

To turn the device on, hold the PWR button (left-most button) for two seconds.
To turn it off, hold the PWR button for four seconds.

## Read received message ("Last check in")

The home page displays how long it has been since the last check-in (last
transmission), as well as the latest received message (if any).

TODO: explain how to use [laitos](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-the-things-network-LORA-tracker-integration) to send downlink message.

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/bi-direction-messages.png" />

## Send outgoing message ("Type a message in morse")

TODO: explain how this works with [laitos](https://github.com/HouzuoGuo/laitos/wiki/%5BWeb-service%5D-the-things-network-LORA-tracker-integration), and explain how the next screen (send
command) works with laitos.

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/type-outgoing-message-in-morse.png" />

## Get my GPS location and time

TODO

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/gps-location-and-time.png" />

## Get environment sensor readings ("Ambient conditions")

TODO
<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/env-sensor-reading.png" />

## Fox-hunt nearby 2.4GHz WiFi transmitters ("WiFi monitor")

TODO

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/wifi-fox-hunt.png" />

## Fox-hunt nearby Bluetooth LE transmitters ("Bluetooth monitor")

TODO

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/bt-fox-hunt.png" />

## LoRaWAN transmission settings

When the device boots up (as well as after a reset), it uses the regular power
mode - with slightly reduced transmitter power (at 14dBm) and lengthened interval
(60 seconds) between transmissions.

Click the user button (centre button) to switch between regular power mode and
boost power mode.

Under the boost power mode, the transmitter transmits at 20dBm and shortens the
transmission interval to 20 seconds.

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/lorawan-settings.png" />

## System status monitor ("Heap usage...")

TODO

<img src="https://github.com/HouzuoGuo/hzgl-lora-communicator/raw/master/media/system-monitor.png" />
