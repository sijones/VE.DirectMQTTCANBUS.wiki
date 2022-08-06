## Welcome to the VE.DirectMQTTCANBUS wiki!

To install the code, download / clone it to your pc, using Arduino IDE compile and flash the code to a ESP32.<br>

You will need the following Libraries added to your Arduino IDE:
[Wifi MQTT Lib](https://github.com/plapointe6/EspMQTTClient)
[Can Bus Lib](https://github.com/coryjfowler/MCP_CAN_lib)
Preference (EEPROM Lib not used currently)

Pin 33 of the ESP32 is connected to VE.Direct device, be careful doing this as the ESP32 is a 3.3v logic level device and some Victron devices use 5v logic levels, my Victron Smart Shunt is a 3.3v device and therefore directly connected, be very careful doing this, you may damage the Victron or ESP32 doing it wrong.<br>

Using a MCP2515 connected to the ESP32 you can send the battery data to your inverter, this is good for people who build their own LifePO4 battery packs, it allows multiple BMS's to be used completely independently and the state of charge is tracked by the smart shunt. <br>

### Shopping List:<br>
Victron Smart Shunt [Link](https://amzn.to/3vMsMdj)<br>
ESP32: [Link](https://amzn.to/3Q9fYpq)<br>
MCP2515 board used: [Link](https://amzn.to/3p0NemU)<br>
48v to 5v DC / DC Convertor: [Link](https://amzn.to/3PjDRJT) this is for the ESP32 to run from the batteries rather than a mains adapter<br><br>

### Home Assistant
Past the following YAML in to your configuration and reload manual MQTT entries

`
switch:
  - platform: mqtt # Again, it's an MQTT device
    name: "PylonTech Protocol" # Choose an easy-to-recognize name
    unique_id: "PylontechProtocol"
    state_topic: "SMARTBMS/Param/EnablePYLONTECH" # Topic to read the current state
    command_topic: "SMARTBMS/set/EnablePYLONTECH" # Topic to publish commands
    qos: 1
    payload_on: "ON" # or "on", depending on your MQTT device
    payload_off: "OFF" # or "off", depending on your MQTT device
    retain: true # or false if you want to wait for changes

  - platform: mqtt # Again, it's an MQTT device
    name: "Force Charge" # Choose an easy-to-recognize name
    unique_id: "ForceCharge"
    state_topic: "SMARTBMS/Param/ForceCharge" # Topic to read the current state
    command_topic: "SMARTBMS/set/ForceCharge" # Topic to publish commands
    qos: 1
    payload_on: "ON" # or "on", depending on your MQTT device
    payload_off: "OFF" # or "off", depending on your MQTT device
    retain: true # or false if you want to wait for changes

  - platform: mqtt # Again, it's an MQTT device
    name: "Discharge Enable" # Choose an easy-to-recognize name
    unique_id: "DischargeEnable"
    state_topic: "SMARTBMS/Param/DischargeEnable" # Topic to read the current state
    command_topic: "SMARTBMS/set/DischargeEnable" # Topic to publish commands
    qos: 1
    payload_on: "ON" # or "on", depending on your MQTT device
    payload_off: "OFF" # or "off", depending on your MQTT device
    retain: true # or false if you want to wait for changes

  - platform: mqtt # Again, it's an MQTT device
    name: "Charge Enable" # Choose an easy-to-recognize name
    unique_id: "ChargeEnable"
    state_topic: "SMARTBMS/Param/ChargeEnable" # Topic to read the current state
    command_topic: "SMARTBMS/set/ChargeEnable" # Topic to publish commands
    qos: 1
    payload_on: "ON" # or "on", depending on your MQTT device
    payload_off: "OFF" # or "off", depending on your MQTT device
    retain: true # or false if you want to wait for changes
`

Disclaimer: Using these links will allow me to earn a little bit of credit on my amazon account.
Wiring diagram will be done shortly.