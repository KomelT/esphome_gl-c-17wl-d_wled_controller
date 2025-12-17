## ESPHome GL-C-17WL-D WRGB Controller

ESPHome configuration for an ESP32-based GL-C-17WL-D LED controller. Exposes a single RGBW light entity to Home Assistant while keeping the VCC latch enabled.

### Hardware map
- GPIO2 → red (active low)
- GPIO4 → green (active low)
- GPIO12 → blue (active low)
- GPIO16 → white (active low)
- GPIO18 → VCC latch; must stay on at all times

![GL-C-17WL-D WRGB Controller](./assets/wiring1.jpg)
![WRGB Strip wiring](./assets/wiring2.jpg)


### Home Assistant secrets required
Place these in your `secrets.yaml` (Home Assistant add-on manages this automatically):

```yaml
homeassistant_api_encryption: "YOUR_API_ENCRYPTION_KEY"
ota_password: "YOUR_OTA_PASSWORD"
wifi_ssid: "YOUR_WIFI_SSID"
wifi_password: "YOUR_WIFI_PASSWORD"
```

### Deploy
1) Copy `rgbw-lights.yaml` into your ESPHome project folder (or add it via the ESPHome dashboard).  
2) Ensure the `secrets.yaml` values above are present.  
3) Click **Install** in ESPHome to compile and flash the ESP32.  
4) Keep GPIO18 asserted (handled automatically on boot) so the controller stays powered.

### Behavior
- On boot, GPIO18 turns on to supply VCC and stays on.  
- Home Assistant sees one RGBW light; ESPHome drives PWM on the WRGB channels (active-low) for smooth control.