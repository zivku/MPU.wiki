# Yocto修改dts與其他.c方式

1. 修改dts與spidev.c :
```
cd ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity_sd-poky-linux-gnueabi/linux-mchp/6.6+git/git/arch/arm/boot/dts/microchip
```
```
gedit at91-sam9x60_curiosity.dts
```
```
cd ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity_sd-poky-linux-gnueabi/linux-mchp/6.6+git/git/drivers/spi
```
```
gedit spidev.c
```
2. 修改完後建立新分支 :
```
cd ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity_sd-poky-linux-gnueabi/linux-mchp/6.6+git/git
```
```
git checkout -b dts-update
```
3. 檢查改動是否如預期 :
```
git status
```
```
git diff arch/arm/boot/dts/microchip/at91-sam9x60_curiosity.dts
```
4. 加入需要生成.patch的檔案 :
```
git add arch/arm/boot/dts/microchip/at91-sam9x60_curiosity.dts
```
```
git add drivers/spi/spidev.c
```
```
git commit -m "sam9x60: update device tree for SPIDEV"
```
```
git format-patch -1 HEAD
```
5. 建立自己的layer :
```
cd ~/git/sam9x60_yocto/poky
```
```
export TEMPLATECONF=${TEMPLATECONF:-../meta-atmel/conf/templates/default}	
```