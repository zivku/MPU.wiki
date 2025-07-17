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
- [dts連結](https://github.com/zivku/MPU/blob/main/ST7701S/at91-sama5d27_som1_ek.dts)

4. rebuild linux kernel :
```
cd /buildroot-mchp/output/build/linux-custom
```
```
rm -rf .stamp_target_installed
```
```
rm -rf .stamp_built 
```
```
cd /buildroot-mchp
```
```
make
```

5. ST7701S是透過9bit 三線SPI進行初始化的panel，而初始化代碼可以參考以下連結 :  
- [init連結](https://github.com/zivku/MPU/blob/main/ST7701S/init)