# Home-Assistant-Aldes-EasyHome-PureAir-Connect-MQTT-Bridge
Home Assistant Add-on for local control of Aldes EasyHome PureAir Connect, by intercepting MQTT/TLS to Azure IoT Hub

Makes the Connect Box believe it is communicating with Aldes Azure IoT Hub cloud, publishes its measurements to Home Assistant via MQTT (automatic discovery), and sends mode commands to it.

## Installation
- ## Add the repository
Note: This is a repository for add-ons (containers), not HACS. Do not add it to HACS (which is for integrations, cards, and themes).

- ## In HAOS:

  - **Select** Settings → Add-ons → Stores (at the bottom) → Add a repository
  - **Enter** URL: https://github.com/DKFR67/Home-Assistant-Aldes-EasyHome-PureAir-Connect-MQTT-Bridge
  - **Tap** Create

- ## Options
  - **device_mac** (required): MAC address of the Wi-Fi module, e.g., '98D8632BD2F1'.
  - **device_suffix** : '_EASYH' for an EasyHome PureAir Ventilation unit.
  - **mqtt_host / mqtt_user / mqtt_password** : Leave blank to automatically use HA's Mosquitto.
  - **topic_prefix** : Topic prefix (default 'aldes/vmc').

## Network Prerequisites
1. The DNS server used by the VMC must resolve `aldesiotsuite.azure-devices.net` to the IP address of your Home Assistant instance. Any DNS server that supports local overrides should work. Replace `192.168.1.10` in the examples below with your Home Assistant IP.

   **Example with AdGuard Home:** go to **Filters → DNS rewrites → Add DNS rewrite**:
   - Domain: `aldesiotsuite.azure-devices.net`
   - Answer: `192.168.1.10`

   **Example with Technitium DNS Server:**
   - Go to **Zones → Add Zone**, enter `aldesiotsuite.azure-devices.net` as the zone name and select **Primary Zone**.
   - In this zone, click **Add Record**: Name `@`, Type `A`, IPv4 Address `192.168.1.10`.

   To check the result, replace `192.168.1.2` with your DNS server IP. The answer should be your Home Assistant IP:

       nslookup aldesiotsuite.azure-devices.net 192.168.1.2

   Make sure the VMC actually uses this DNS server (usually set in your router's DHCP settings). If it still connects to the Aldes cloud, restart the Connect Box.

2. Port `8883` on the Home Assistant host must be available for this add-on. If the Mosquitto add-on is using it, disable that port mapping in the Mosquitto add-on's **Configuration → Network** section (clear the field), then restart Mosquitto. Skip this if other devices need Mosquitto on port `8883`: both cannot use the same port.

3. Only run one bridge at a time: stop any other Aldes bridge before starting this one.

## Credits
Inspired by [djo1338/aldes-mqtt-bridge](https://github.com/djo1338/aldes-mqtt-bridge) and the work of [aalmazanarbs/hassio_aldes](https://github.com/aalmazanarbs/hassio_aldes)
Adapted to my ventilation unit model and packaged as an add-on that can be used directly in Home Assistant.
