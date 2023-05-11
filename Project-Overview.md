# General Project Overview


# System Overview:
## Project System Overview
## System Integration
**Air Quality Monitoring Sensing Units:**
* **Temperature** from the HTS221
* **Air Pressure** from the LPS22HB
* **Humidity** from the HTS221
* **Air Quality** (CO2 and TVOC) from the CCS811

There are two air quality monitoring sensors in total.

It should also be mentioned that Bluetooth functionality is utilised on each weather station to send readings to the base node (nRF52840 Dongle).

## Wireless Network Communication

# Web Dashboard

# KPIs
**1. Web Dashboard Output:**
Temperature, air quality, humidity, and air pressure from the four stations (uploaded to the IoT database) should be displayed with little latency on the web dashboard.

**2. Accurate Sensor Readings:**
The two stations should provide approximately the same results when in the same environment and provide different results when in differing environments.