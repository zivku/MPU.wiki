# 以buildroot環境ATSAMA5D27 SOM為例點亮ST7701S

1. 進入以下路徑 :
```
cd /buildroot-mchp/output/build/linux-custom/drivers/gpu/drm/panel
```
2. 開啟panel-simple.c :
```
gedit panel-simple.c
```
按照以下進行參數修改 :
![1](https://github.com/zivku/MPU/blob/main/ST7701S/image/panel-simple.png)

3. 進入dts路徑 :
```
cd /buildroot-mchp/output/build/linux-custom/arch/arm/boot/dts/microchip
```
參考以下文件修改 :  
[dts連結](https://github.com/zivku/MPU/blob/main/ST7701S/at91-sama5d27_som1_ek.dts)