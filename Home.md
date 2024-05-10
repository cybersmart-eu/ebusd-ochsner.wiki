Welcome to the ebusd-ochsner wiki!

# Ochsner Air 11 C11A Heatpump - connect eBUS with [ebusd](https://github.com/john30/ebusd)
## Intro:
This Wiki is intended to provide some insights into **my specific setup** to connect an Ochsner Heatpump via eBUS to a Raspberry Pi running [ebusd](https://github.com/john30/ebusd). For the physical connection between the Raspberry Pi and the Ochsner Heatpump, an adapter (piece of hardware connected to the eBUS and the Raspberry Pi) is required. While there are several eBUS adapters available in the market, the adapters provided by [John](https://github.com/john30) is a good choice, as the later versions (V3 onwards) provide automatic signal leveling and interfaces for Raspberry GPIO direct serial connections, Wifi and (optionally with some add-on) RJ45 Ethernet.

## Motivation and Goals
So you might wonder why I am connecting a Raspberry Pi to my Ochsner Heatpump and what the (intended) benefits are?
I am a Smart-Home enthusiast and whatever technical devices I have in my Home - I always try to get some insights into the devices and some data out of them for further processing.
In this specific case, my first intention was to "monitor" the data I can fetch from the Heatpump, put relevant data into a timeseries database and visualize the data of interest. Thus I not only have a history record, but also some visual representation of the data assisting me in optimizing my overall heating system in my house.

However, now I am on the next level and I am also writing data to the Heatpump, which (disclaimer) is on my own risk, as this could have the potential to damage the heatpump - so everyone trying the same - it is on your own responsility and risk and I do not recommend it if you do not know what you are doing.
The good thing here - I am accessing the Heatpump only on "User Level", so I can remotely only change settings which I could also change on the OTE controller of the Heatpump itself.

## My Setup in a nutshell
MY Setup consists of a **Rasberry Pi 3B with the ebus Adapter Version 3.1 attached directly via GPIO Pins** for direct serial connection (thus avoiding any latency issues you might experience if you connect ebusd with the Adapter via WiFi or Ethernet).

The Raspberry Pi 3B has the latest (as of writing this article) Raspberry OS (64bit bookworm) installed in the "Lite" version, without graphical user interface, which means you should have at least some experience with Linux operating systems.

The Software required for my basic setup is limited to [ebusd](https://github.com/john30/ebusd) and I highly recommend to closely follow the documentation provided by John, especially for the correct configuration of the serial interface of the Raspberry Pi. The [Wiki](https://github.com/john30/ebusd/wiki) provided by John is excellent.

**Note:**
While I have the ebus Adapter [Adapter Version 3.1](https://adapter.ebusd.eu/v31) installed in my setup, the latest Version is [Adapter Shield](https://adapter.ebusd.eu/v5/)v5 but that does not make much of a difference, except for the combination of which Adapter and which Raspberry Pi model you are connecting - **please check specific instructions in John's [Wiki](https://github.com/john30/ebusd/wiki)**.

Once you have installed ebusd and checked that the adapter works as it should, the real work starts here. The magic comes with the correct configuration files required to decode the messages on the eBUS and make them "human readable".
For each vendor of an eBUS connected device, specific eBUS messages are defined and used - so there is no "one config fits it all"!
For Ochsner Heatpumps, the controllers used are 3rd Party devices from "TEM" which are well documented, however, the specific eBUS addresses where relevant data can be found might differ from model to model. But the approach for decoding is always the same and John provides very good tools for decoding and understanding the data.

In case you have the same Ochsner model in use - you can just use my configuration files and you are ready to go and fetch some data.

I am not going to repeat the instructions provided by John, but I will give some insights to better understand the overall solution.

### Why not in a Docker container?
You might ask this as today several gateway solutions are provided as Docker containers and easy to install on a Docker host. I also like Docker for some gateway solutions, but in this case **I decided to go for a native installation as I wanted to have full control on the command-line AND the best serial integration with the Raspberry Pi to avoid any obstacles** when getting this up and running. So please keep in mind - whatever I am writing down here is based on a directly installed ebusd on Raspberry OS Lite. Some things might be different if you are running ebusd as a Docker image.

### Is a Raspberry Pi 3B sufficient?
Definitely "yes" as the load is very low and the CPU temperature does not require active cooling. The Raspberry Pi culd easily be also used to host an MQTT Broker (recommend Mosquitto), an InfluxDB, Grafana and Node-RED. What I wouldn't do is install ioBroker or Home Assistant or some other more hevy stuff on this machine, but the before mentioned Software is ok to be installed, when not used for many other purposes.

Generally speaking, a Rasperry Pi 3B with an eBUS adapter could be configured as a single data collection and visualisation solution for Heatpump monitoring - one box provides it all.

You could then just access the graphical (Grafana) interface and see all relevant data in nice and handy dashboards and in case of questions or issues just show the maintenance guy from the vendor, when he comes for inspection.


## Controller is running and data comes in
So back to the roots. What's next once ebusd is up and running with a valid configuration file (check incoming data with `ebusctl listen` command and you will see the data dropping in. 
**More details on the usage of ebusd in general, specific commands I consider important and my configuration files are provided in my [Repo](https://github.com/cybersmart-eu/ebusd-ochsner)**.

You just need to know what you want to do with the data. The standard configuration has an MQTT client embedded so once an MQTT broker has been installed (on the RaspPin on your network or even in the Cloud) and configured in ebusd, all data can be fetched with a subscribed MQTT Client (and you can also publish data to be written on the eBUS). This allows integration with many Home Automation Solutions via MQTT (like Home Assistant, Timberwolf Server, ioBroker, Node-RED and hundreds of other solutions).

So MQTT is the best choice to interact with the eBUS via ebusd to read and write data for further processing and automation. An eBUS <-> MQTT Gateway has been established.

## What to do with your eBUS Gateway?
Well, I am collecting relevant data points in an InfluxDB and have created a Grafana Dashboard used to monitor and display graphs on temperatures and some status information (energy consumptions, generated energy, operational cycles and hours). In addition I have added a dedicated energy meater for the heatpump and integrated the data from there (via Modbus) also with InfluxDB and Grafana, so I can also record and display the actual power consumption providing even more details for analysis. 

To optimize the Heatpump I can now create simple logic-flows (e.g. in Node-RED or in my Home Automation System (Timberwolf Server) to switch the Heatpump to different modes, set the setpoints for some tmeperatures (e.g. hotwater temperature), change the heating curves when required (e.g. increase room temperature by adoption of the heating curves, although I have no direct regulator for room temperture connected to the heatpump).

This allows me to better understand the overall system and dynamically optimize the energy consumption based on different parameters (e.g. night-mode, party-mode, holiday-mode can easily be set now from the home automation system instead of the OTE controller display on the heatpump).


## Whats next?
So this is just a generic, high-level overview of my setup, not much details here for now, but if you are really interested in digging deeper with your own Ochsner Heatpump, in my Repository I will provide more information including my config files, some additional documntation and tables which had been created in several hours and days of work to document, fetch and understand all data the Heatpump can deliver.
I will also provide some links to some other fellow Ochsner Heatpump owners contributing with their specific setups and configuration files.

I hope this information is helpful for everyone interested in having their Ochsner Heatpump connected to a Home Autmation solution providing much more capabilities to optimize (Comfort and energy/cost savings) their environment.

