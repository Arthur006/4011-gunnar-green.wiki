# General Project Overview
## Project Description:
The project chosen was "B.1 Outdoor Air quality and Weather station network" using IoT blockchain.
For this task, two Thingy52s were used as weather stations which would measure the air quality and various other readings to be eventually shown on a web dashboard and uploaded to the IoT blockchain. Data both on the web dashboard and IoT blockchain would be uploaded from a Python program. Furthermore, this data would be acquired over serial from a base node (nRF52840 Dongle) which would receive the weather station readings over Bluetooth.

# System Overview:
## Top Level System Overview
![](https://github.com/Arthur006/4011-gunnar-green/blob/main/wiki-resources/TopLevelSystemOverview2.png)
The above block diagram illustrates the various components and sub-systems included in the project.

## Top Level Software Overview
![](https://github.com/Arthur006/4011-WeatherStation/blob/main/wiki-resources/TopLevelSoftwareOverview.png)
For the project, three different pieces of software were created. These were the python PC program, base node code and weather station sensing unit code.

## System Integration
**Air Quality Monitoring Sensing Units (Thingy52):**
* **Temperature** from the HTS221 (built-in)
* **Air Pressure** from the LPS22HB (built-in)
* **Humidity** from the HTS221 (built-in)
* **Air Quality** (CO2 and TVOC) from the CCS811 (built-in)

There are two air quality monitoring sensing units in total. The only required data is an air quality reading from each of the weather stations but, additional readings were chosen to be collected as well.

It should also be mentioned that Bluetooth functionality is utilised on each weather station to send readings to the base node (nRF52840 Dongle).

## Wireless Network Communication
The wireless network is described by the following diagram:
![Wireless Network Diagram](https://github.com/Arthur006/4011-WeatherStation/blob/main/wiki-resources/WirelessNetworkDiagram.drawio.png)

Evidently the weather stations are utilizing BLE connections to the base node. 

The base node communicates the readings to a python script running on the PC.

The python script then commits these readings to a IoT Blockchain through a Web3 API.

![Communication Protocol Diagram](https://github.com/Arthur006/4011-gunnar-green/blob/main/wiki-resources/Protocol.png)

# Web Dashboard
![](https://github.com/Arthur006/4011-gunnar-green/blob/main/wiki-resources/WebDashboardExample.PNG)
The web dashboard is used to display the 2 sets of weather station readings in real time with little latency.
An example screenshot is displayed above.

# IoT Blockchain
The blockchain is used to store sensor data.

_Will be updated with details when complete_

# KPIs
**1. Web Dashboard Output:**
Temperature, air quality, humidity, and air pressure from the four stations (uploaded to the IoT database) should be displayed with little latency on the web dashboard.

**2. Accurate Sensor Readings:**
The two stations should provide approximately the same results when in the same environment and provide different results when in differing environments. These readings should also make logical sense (e.g., a temperature of about 25°C would be expected if indoors).

**3. Weather Station Bluetooth Connectivity:**
Stations should be able to automatically connect and disconnect with the base node depending on their position (i.e., in range or out of range of the base node) and power state.

**4. IoT Blockchain Functionality:**
Sensor readings collected on the base node should be able to be sent to the IoT blockchain for the web dashboard to read.

**5. Functional with 2 or Less Weather Stations:**
The whole system should be able to function with any number of weather stations within 0 to 2.
