Install Visual Code, within Visual Code install the platformio and github extensions.

From the github extension clone this repository [repo](https://github.com/sijones/VE.DirectMQTTCANBUS.git) 

Change branch to testing using the bottom left (may say main not testing)
![Screenshot 2023-04-09 155143](https://user-images.githubusercontent.com/6588984/230781574-d9114495-863b-4a42-850d-3edbdc259604.png)

Then click on origin/testing to checkout this branch. 
![Screenshot 2023-04-09 155135](https://user-images.githubusercontent.com/6588984/230781619-0eebf354-9892-47da-ab9b-7c22a3b07880.png)

Select the device you are going to program esp32dev/m5stack-grey/m5stack-core2 from the environment option (click here):

![Screenshot 2023-04-09 135507](https://user-images.githubusercontent.com/6588984/230782160-fcd7bc5b-7fd2-486e-8c37-88fa676ada50.png)
Then choose one:

![Screenshot 2023-04-09 135525](https://user-images.githubusercontent.com/6588984/230782173-1ff3d1ea-d3e8-4363-96fd-76cef6cc95f9.png)
Then click on the Terminal menu item then choose Run Task and you need to complete 2 tasks, the first is to flash the firmware, second is to flash the webpage data in to the LittleFS partition.
The 2 tasks are called: 
PlatformIO: Upload([device chosen])
PlatformIO: Upload Filesystem Image([device chosen])

![Screenshot 2023-04-09 135706](https://user-images.githubusercontent.com/6588984/230782313-52d2e6ff-4400-4630-b608-d1e5f6338898.png)

If you've chosen esp32dev and you can't see an option, scroll to the bottom of the task list, click on PlatformIO then all tasks are shown.

Once you've done the above, your device should boot and offer an Access Point called DIY-SMARTBMS, join it, then open a web browser and go to: 192.168.4.1, click scan to scan all available networks, choose the SSID (if it's already on the first make sure to click on it and leave the text box to save the setting, enter your Wi-Fi password, fill out the rest of the configuration as you wish.

Reboot and apply, the device should reboot and join your Wi-Fi network, you'll then need to find the IP address if you're using a ESP32 from your router or have the serial monitor connected and the IP address will be shown in the serial data.

Important Web Info: a value is only saved when you leave the box, so making a change and then clicking Reboot and Apply can make it not see the change, make sure you click outside of a textbox to save the data.

BMS data tab doesn't save to EEPROM, any changes are for real time only, if you want it used after a reboot, click the Save to EEPROM.