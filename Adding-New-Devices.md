# Adding Support for new Devices

If you want to help with adding support for your device, you can try adding it manually with this integration and provide diagnostics data.

First, you have to install this repo https://github.com/GnoX/ha-ef-ble as HACS integration and install pre-release version [v0.16.0-a.2](https://github.com/GnoX/ha-ef-ble/releases/tag/v0.16.0-a.2).

## 1. Add Integration

Click Add Integration
![step_1_a](https://github.com/user-attachments/assets/77c0944e-65a3-4bf3-81f8-4d1b61722e50)

Search for Ecoflow and add it
![step_2](https://github.com/user-attachments/assets/19b27290-7832-40c0-af2b-41391b5fca15)

## 2. Select the Device and Configure

If you get the message that no supported Ecoflow devices were found, make sure that Ecoflow app is not connected through bluetooth and the device is close to the receiver. You may need several attempts to add integration before the devices appear.

Select the device and hit next.

![step_3](https://github.com/user-attachments/assets/8573d76b-4f17-4703-801a-836ac0d337d2)

Fill in your user id if you already retreived it or get it from Ecoflow servers by providing your login info and click submit - this will fill the Ecoflow user id for you. Password is not stored anywhere on the system.

Once you filled in your user id, you can click submit to connect to the device - this will also validate your user id.

This step may take up to 20 seconds.

![step_4b](https://github.com/user-attachments/assets/37c35e0f-8fde-4018-9b71-b99ee27f962f)

If you get any errors, retry it several times. If it does not work after several attempts and you're getting connection timed out or device disconnected errors, it is very likely that additional reverse engineering has to be done - we can provide some hints, but it is highly technical.

You can try enabling log option `Log device connection requests and responses`, look at the logs to diagnose the issue and create an issue on Github.
![step_4c](https://github.com/user-attachments/assets/131f49c6-78cb-4174-88d6-ad3890123291)

## 3. Get Diagnostics Info

If possible, the device should have most of the available ports under load and be charging during the collection stage as this will definitely tell us what fields are being used (some of the disabled fields still show in the data as zeroes so its harder for us to pick fields).

If the device was successfully created in HA, you can upload diagnostics data to the issue and that will help us add the support for the device. To get the diagnostics data, click on the newly created device, wait until Collecting diagnostics data sensor changes to done and click Download Diagnostics. 

![step_5](https://github.com/user-attachments/assets/f219db3b-94d0-486c-96d4-64b48090a66c)
![step_6_a](https://github.com/user-attachments/assets/44cfc2e1-3832-466c-b671-185f439f9f49)

