Current Project Structure Details

DWIN_ESP32
├── CMakeLists.txt
├── README.MD
├── platformio.ini
├── src
│   ├── CMakeLists.txt
│   ├── commands.c
│   ├── commands.h
│   ├── device_config.c
│   ├── device_config.h
│   ├── display
│   │   ├── dwin.c
│   │   ├── dwin.h
│   │   ├── dwin_lcd.c
│   │   └── dwin_lcd.h
│   ├── main.c
│   ├── networking
│   │   ├── net.c
│   │   ├── net.h
│   │   ├── wifi_config.c
│   │   └── wifi_config.h
│   ├── printer_base.c
│   ├── printer_base.h
│   ├── printers
│   │   ├── klipper_printer.c
│   │   ├── printer_data.h
│   │   └── printer_driver_base.h
│   ├── serial_prompt.h
│   └── utils
│       ├── language_en.h
│       ├── utils.c
│       └── utils.h
└── test
    └── README