# UART

1.      cd buildroot-at91/output/build/linux-custom/arch/arm/boot/dts
2.      vim at91-sama5d27_som1_ek.dts

3. 預設的UART2如下圖所示 : \
![1](https://github.com/zivku/MPU/blob/main/image/pin/dts.png)

4.      vim sama5d2-pinfunc.h
5. 文件定義 另一組同屬於UART2的為PD23與PD24 如下圖 :\
![2](https://github.com/zivku/MPU/blob/main/image/pin/pinfun.png)
![3](https://github.com/zivku/MPU/blob/main/image/pin/pinfun2.png)

6. 重新編譯kernel
7.      sudo rm .stamp_built
8.      sudo rm .stamp_target_installed
![4](https://github.com/zivku/MPU/blob/main/image/pin/rebuild.png)
![5](https://github.com/zivku/MPU/blob/main/image/pin/rm.png)

9. 重新make\
![6](https://github.com/zivku/MPU/blob/main/image/pin/make.png)

# SPI

1.      cd /buildroot-at91/output/build/linux-custom/arch/arm/boot/dts
2.      vim at91-sama5d27_som1_ek.dts
新增下列內容 : \
![7](https://github.com/zivku/MPU/blob/main/image/pin/spi_dts.png)

3.      cd /buildroot-at91/output/build/linux-custom/drivers/spi
4.      vim spidev.c
新增下列內容 : \
![8](https://github.com/zivku/MPU/blob/main/image/pin/spidev.png)

5.      cd buildroot-at91
6.      make linux-menuconfig

7. Device Drivers ->enter\
![9](https://github.com/zivku/MPU/blob/main/image/pin/DD.png)

8. SPI support->enter\
![10](https://github.com/zivku/MPU/blob/main/image/pin/sup.png)

9. User mode SPI device driver support-> 空白鍵切換至<*> -> Save -> Exit\
![11](https://github.com/zivku/MPU/blob/main/image/pin/user.png)

14. 重新編譯kernel : \
10.     cd buildroot-at91
11.     make linux-rebuild
12.     make dt-overlay-mchp-rebuild
13.     make

