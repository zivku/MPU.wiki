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
5. 建立自己的layer(如果已有自己的layer則建立相對應路徑加入.bbappend) :
```
cd ~/git/sam9x60_yocto/poky
```
```
export TEMPLATECONF=${TEMPLATECONF:-../meta-atmel/conf/templates/default}	
```
```
source oe-init-build-env build-microchip
```
```
bitbake-layers create-layer ~/git/sam9x60_yocto/meta-mycustom
```
```
bitbake-layers add-layer ~/git/sam9x60_yocto/meta-mycustom
```
```
mkdir -p ~/git/sam9x60_yocto/meta-mycustom/recipes-kernel/linux/linux-mchp/sam9x60
```
6. 將建立的.cfg或.patch放在此目錄下 :
```
cd ~/git/sam9x60_yocto/meta-mycustom/recipes-kernel/linux/linux-mchp/sam9x60
```
```
cp ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity_sd-poky-linux-gnueabi/linux-mchp/6.6+git/git/0001-sam9x60-update-device-tree-for-SPIDEV.patch .
```
```
cp /home/ziv/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity_sd-poky-linux-gnueabi/linux-mchp/6.6+git/fragment.cfg .
```
7. 建立.bbappend將dts與.cfg覆蓋在MCHP layer之上 :
```
gedit ~/git/sam9x60_yocto/meta-mycustom/recipes-kernel/linux/linux-mchp_6.6.51.bbappend
```
.bbappend中貼上以下內容 :
```
FILESEXTRAPATHS:prepend := "${THISDIR}/linux-mchp/sam9x60:"
SRC_URI:append:sam9x60 = " \
    file://0001-sam9x60-update-device-tree-for-SPIDEV.patch \
    file://fragment.cfg \
"
```
8. 確認layer的結構樹 :
```
cd ~/git/sam9x60_yocto/poky
```
```
source oe-init-build-env build-microchip
```
```
tree ~/git/sam9x60_yocto/meta-mycustom/recipes-kernel/linux
```
確認 layer 結構如下：  
/home/ziv/git/sam9x60_yocto/meta-mycustom/recipes-kernel/linux  
├── linux-mchp  
│ └── sam9x60  
│ ├── 0001-sam9x60-update-device-tree-for-SPIDEV.patch  
│ └── fragment.cfg  
└── linux-mchp_6.6.51.bbappend  

9. 重新編譯kernel與燒錄映像 :
```
    MACHINE=sam9x60-curiosity bitbake -c clean virtual/kernel
```
```
    MACHINE=sam9x60-curiosity bitbake linux-mchp -c compile -f
```
```
    MACHINE=sam9x60-curiosity bitbake linux-mchp -c deploy -f
```
```
    MACHINE=sam9x60-curiosity bitbake microchip-graphics-image
```