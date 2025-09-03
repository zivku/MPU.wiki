# Yocto建立開機service啟用腳本

##  前言

在進行本教學前，請先確認您已建立自己的 Yocto Layer。  
若尚未建立，建議先參考以下相關教學，以便順利進行後續整合與開發：

- 🔧 [Yocto - Linux Menuconfig 設定教學](https://github.com/zivku/MPU/wiki/yocto_linux_menuconfig)  
- 🌳 [Yocto - DTS 與驅動修改說明](https://github.com/zivku/MPU/wiki/yocto_dts)

##  教學

1. 展開dt-overlay目錄 :
```
cd ~/git/sam9x60_yocto/poky
```
```
source oe-init-build-env build-microchip
```
```
MACHINE=sam9x60-curiosity bitbake dt-overlay-mchp -c unpack -f
```

2. 修改dt-overlay :
```
cd ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity-poky-linux-gnueabi/dt-overlay-mchp/1.0+git/git
```
```
cd sam9x60_curiosity/
```
```
gedit sam9x60_curiosity_pda5.dtso
```
```
cd ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity-poky-linux-gnueabi/dt-overlay-mchp/1.0+git/git
```
```
git checkout -b dt-overlay-update
```

3. 建立patch :
```
git add sam9x60_curiosity/sam9x60_curiosity_pda5.dtso
```
```
git commit -m "sam9x60: update overlay for LCD/Touch"
```
```
git format-patch -1 HEAD
```

4. 添加patch檔至環境中 :
```
cd ~/git/sam9x60_yocto/meta-mycustom/recipes-bsp
```
```
mkdir -p dt-overlay-mchp/files
```
```
cd dt-overlay-mchp/
```
```
gedit dt-overlay-mchp_git.bbappend
```

加入以下內容 :
```
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
SRC_URI:append = " \
    file://0001-sam9x60-update-overlay-for-LCD-Touch.patch \
"
```
```
cd files/
```
```
cp ~/git/sam9x60_yocto/poky/build-microchip/tmp/work/sam9x60_curiosity-poky-linux-gnueabi/dt-overlay-mchp/1.0+git/git/0001-sam9x60-update-overlay-for-LCD-Touch.patch .
```

5. 重新build :
```
cd ~/git/sam9x60_yocto/poky
```
```
source oe-init-build-env build-microchip
```
```
tree ~/git/sam9x60_yocto/meta-mycustom/recipes-bsp/dt-overlay-mchp/
```
```
MACHINE=sam9x60-curiosity bitbake -c clean dt-overlay-mchp
```
```
MACHINE=sam9x60-curiosity bitbake dt-overlay-mchp -c compile -f
```
```
MACHINE=sam9x60-curiosity bitbake dt-overlay-mchp -c deploy -f
```
```
MACHINE=sam9x60-curiosity bitbake microchip-graphics-image
```