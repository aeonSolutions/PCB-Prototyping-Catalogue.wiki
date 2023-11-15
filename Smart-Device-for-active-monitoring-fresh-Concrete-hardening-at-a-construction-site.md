[Home](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki) >> [Smart Device for active monitoring fresh Concrete hardening at a construction site](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Smart-Device-for-active-monitoring-fresh-Concrete-hardening-at-a-construction-site)

<p align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/PCB-Prototyping-Catalogue/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change Language</a> <br>
Last update: 15-11-2023
</p>

This smart device is able to do active monitoring of fresh concrete at any construction site to determine accurately the concrete strength by the hour. This gives an advantage to a construction site team, as is able to accurately know the exact day the concrete structural element can have formworks removed and this saves time and money. The one available here on GitHub can be customized to function without the need for a cloud server, and instead provide the information on the smart device display only. It can also be configured to do measurements upload to a local server located inside the construction site. 


This WIKI contains instructions on how to assemble a smart PCB able to monitor Fresh Reinforced concrete Hardening to determine concrete maturity and estimate its strength. 
The smart PCB is a 12-bit smart DAQ. The Gerber files can be downloaded on this [repository](https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity). Those who prefer buying already assembled, ready to deploy, and do live monitoring at a construction site can buy at my [Tindie store](https://www.tindie.com/stores/aeonlabs/).  

Nowadays there are many sensors that can be connected for this monitoring task. The most common for this kind of applications are the Sensorion SHt3x, and the Maxim Integrated DS18B20 (see part list below).

This smart device has the ATSHA204A chip a SHA-256 high-security hardware authentication IC for secure and unique data exchange and communication between the smart DAQ and the Edge server.

<p align="center">
<img src="https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity/blob/main/designs/smart%20concrete%20maturity%20inside%20transparent%20enclosure.jpeg" height="350">
</p>

The proposed assembly solution utilizes a LiPo 2000mAh battery and is able to monitor, in regular intraday intervals, and send data to a nearby edge server using WIFI or Bluetooth BLE for more than one month without requiring a recharge. Other smart device setup solutions are possible. For instance, the one with a LiPo battery is suitable for embedding the smart device inside the concrete element itself one wants to do monitoring. Is also possible to embed the sensor probe into the fresh concrete while the smart DAQ enclosure is placed at the surface of the concrete element. Depending on power availability the smart DAQ has a built-in micro USB plug able to connect to any USB smartphone or tablet charger.

<p align="center">
<img src="https://github.com/aeonSolutions/AeonLabs-Monitor-Fresh-Reinforced-concrete-Hardening-Strength-maturity/blob/main/designs/smart%20concrete%20maturity%20inside%20enclosure.jpeg" height="350">
</p>

<br>

### Index

**Device Specifications**

- [Hardware specifications](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Smart-Device-for-active-monitoring-Concrete---Hardware-specifications)
- [Device Connectivity and Plugs](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Device-Connectivity-and-Plugs)
- [Concrete Maturity Models for Strength estimation](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Concrete-Maturity-Models-for-Strength-estimation-available-on-the-Smart-Device-for-active-monitoring--Concrete)

<br>

**Smart Device Assembly**
 
  - [Compatible LiPo Bateries](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Compatible-LiPo-Bateries-for-the-Smart-Device-for-active-monitoring-Concrete)
  - [Compatible Temperature Sensors](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Compatible-Temperature-Sensors--for-the-Smart-Device-for-active-monitoring-Concrete)
  - [Waterproof ABS Enclosure](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Waterproof-ABS-Enclosure-for-the-Smart-Device-for-active-monitoring-Concrete)
  - [Assembly Instructions](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Assembly-Instructions-of-the-Smart-Device-for-active-monitoring-Concrete) 

<br>

**Communication with the Smart Device**

- [Introduction](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Communication-with-the-Smart-Device--for-active-monitoring-fresh-Concrete)
- [GBRL style commands](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/GBRL-style-commands-for-the-Smart-Device-for-active-monitoring--of-Concrete)
- [Upload measured data to a Data Repository](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Upload-measured-data-to-a-Data-Repository-from-the-Smart-Device-for-active-monitoring-of-Concrete)

<br>

**Setup & Configuration to do Concrete Active Monitoring**

- [Initialization / Reinitialization of the Smart Device](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Initialization---Reinitialization-of-the-Smart-Device-for-active-monitoring-fresh-Concrete-hardening-at-a-construction-site)
- [Device Configuration and Type of Concrete Measruments](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/wiki/Device-Configuration-and-Type-of-Concrete-Measurements-for-active-monitoring-fresh-Concrete-hardening)


<br>

**Apps Compatible with this smart Device**

  - [BLE Terminal Android App](https://play.google.com/store/apps/details?id=com.mightyit.gops.bleterminal&hl=en&gl=US&referrer=utm_source%3Dgoogle%26utm_medium%3Dorganic%26utm_term%3Dble+terminal&pcampaignid=APPU_1_YoUDZLWFO8mG9u8P1YiVyAI)

<br>
<br>


