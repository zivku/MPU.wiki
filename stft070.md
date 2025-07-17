# 以buildroot環境ATSAMA5D27 SOM為例點亮STFT070FIC50RBJ50及goodix觸控GT911

1. 進入以下路徑 :
```
cd /buildroot-mchp/output/build/linux-custom/drivers/gpu/drm/panel
```
2. 開啟panel-simple.c :
```
gedit panel-simple.c
```
按照以下進行參數修改 :  
![1](https://github.com/zivku/MPU/blob/main/STFT070/image/spec_timing.png)
![2](https://github.com/zivku/MPU/blob/main/STFT070/image/panel-simple.png)

3. 進入dts路徑 :
```
cd /buildroot-mchp/output/build/linux-custom/arch/arm/boot/dts/microchip
```
參考以下文件修改 :  
- [dts連結](https://github.com/zivku/MPU/blob/main/STFT070/at91-sama5d27_som1_ek.dts)

4. 啟用GT911 dirver :
```
cd buildroot-mchp/
```
```
make linux-menuconfig
```
在選單中依序啟用以下選項：  
```
    Device Drivers --->  
        Input device support --->  
            [*] Touchscreens --->  
                <*> Goodix I2C touchscreen  

        [*] HID bus support  --->  
            <*>   I2C HID support  --->  
                <*> Driver for Goodix hid-i2c based devices on OF systems  
```

Save  
Exit  

5. rebuild linux kernel :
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

