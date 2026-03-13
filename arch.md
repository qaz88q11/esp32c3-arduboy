```mermaid
flowchart TD
    MCU[ESP32C3 Mini]
    OLED[SSD1306 OLED 128x64]
    BTN[6个按键]
    
    MCU -->|I2C: GPIO8/9| OLED
    MCU -->|GPIO: 5,6,7,0,1,10| BTN
```
