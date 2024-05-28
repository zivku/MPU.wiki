# UART

1.      cd buildroot-at91/output/build/linux-custom/arch/arm/boot/dts
2.      vim at91-sama5d27_som1_ek.dts

3. 預設的UART2如下圖所示 : \
![1](https://github.com/zivku/MPU/blob/main/image/pin/dts.png)

4.      vim sama5d2-pinfunc.h
5. 文件定義 另一組同屬於UART2的為PD23與PD24 如下圖 :\
![2](https://github.com/zivku/MPU/blob/main/image/pin/pinfun.png)
![3](https://github.com/zivku/MPU/blob/main/image/pin/pinfun2.png)

6. 重新編譯kernal
7.      sudo rm .stamp_built
8.      sudo rm .stamp_target_installed
![4](https://github.com/zivku/MPU/blob/main/image/pin/rebuild.png)
![5](https://github.com/zivku/MPU/blob/main/image/pin/rm.png)

9. 重新make\
![6](https://github.com/zivku/MPU/blob/main/image/pin/make.png)