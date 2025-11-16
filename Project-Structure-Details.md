Current Project Structure Details

```bash
DWIN_ESP32
├── CMakeLists.txt
├── README.MD
├── platformio.ini
├── asserts
│   └──  imgs                         // Contains images
├── docs
│   ├── diagrams                     // diagrams for code flow
│   │   ├── src                      // plantuml seq diagrams
│   │   └── out                      // svg images
├── src
│   ├── CMakeLists.txt
│   ├── commands.c                    // Custom commands for serial prompt feature 
│   ├── commands.h
│   ├── device_config.c               // APIS to save and load data from nvs storage
│   ├── device_config.h
│   ├── display                       // Display driver code 
│   │   ├── dwin.c                    // Low level apis to communicated with the display via UART
│   │   ├── dwin.h
│   │   ├── dwin_lcd.c                // UI managmenet code and APIs for upper layer
│   │   └── dwin_lcd.h
│   ├── main.c                        // Main function; start of the firmware
│   ├── networking                    // Wifi connection/disconnect apis; Rest APIS to fetch data from endpoints 
│   │   ├── net.c
│   │   ├── net.h
│   │   ├── wifi_config.c
│   │   └── wifi_config.h
│   ├── printer_base.c                 // Printer update and fetch tasks 
│   ├── printer_base.h                 
│   ├── printers                       // Dir to add custom printers
│   │   ├── klipper_printer.c
│   │   ├── printer_data.h             // Wraper new printers have to include
│   │   └── printer_driver_base.h      // APIS that printers have to implement
│   ├── serial_prompt.h                // Enables serial command prompt
│   └── utils                          // Contains helper function and macros
│       ├── language_en.h
│       ├── utils.c                    // Contains JSON parser fucntions
│       └── utils.h
└── test
    └── README
```