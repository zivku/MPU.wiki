# OPC UA Build Environment Setup for Buildroot on Microchip MPU

本說明文件記錄了如何在 Buildroot 環境中建置 OPC UA 支援，包含 `open62541`、`libmodbus`、`mosquitto`、`paho-mqtt` 等元件，並在 Microchip 的 Linux MPU 平台（如 SAMA5D27/SAM9X60）上進行交叉編譯與測試。

---

1. 進入 Buildroot 環境後，透過 `menuconfig` 勾選以下套件 :
```
cd buildroot-mchp
```
```
make menuconfig
```
參照以下勾選 :
```
Target packages --->
    Libraries --->
        Networking --->
            [*] libmodbus
            [*] libmodsecurity
            [*] open62541
            -*- paho-mqtt-c
            [*] paho-mqtt-cpp
    Networking applications --->
        [*] mosquitto
        [*] install the mosquitto broker
```