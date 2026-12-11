# Connect this project to Blynk

1. In Blynk Console, create a template for an ESP32 device and add two **Double** datastreams:
   - `V0`: temperature, in degrees Celsius
   - `V1`: humidity, in percent
2. Create a device from the template and copy its template ID, template name, and device auth token.
3. Put those values in `include/blynk_config.h`. The example format is in `include/blynk_config.example.h`. Keep the device auth token private; the local config file is excluded from Git.
4. Add widgets to the device dashboard using datastreams V0 and V1, then build and run the ESP32 project.

The sketch uses the Wokwi guest Wi-Fi network. If the credentials are empty, it still runs the sensor and OLED but does not attempt to connect to Blynk.
