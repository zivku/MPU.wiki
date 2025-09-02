# Yocto建立開機service啟用腳本

##  前言

在進行本教學前，請先確認您已建立自己的 Yocto Layer。  
若尚未建立，建議先參考以下相關教學，以便順利進行後續整合與開發：

- 🔧 [Yocto - Linux Menuconfig 設定教學](https://github.com/zivku/MPU/wiki/yocto_linux_menuconfig)  
- 🌳 [Yocto - DTS 與驅動修改說明](https://github.com/zivku/MPU/wiki/yocto_dts)

如果您尚未熟悉如何將應用程式進行交叉編譯，請參考下列教學：

- 🛠️ [Yocto - Cross Compile 教學](https://github.com/zivku/MPU/wiki/yocto_crosscompile)

##  教學

1. 建立放入腳本的recipe :
```
cd ~/git/sam9x60_yocto/meta-mycustom
```
```
mkdir -p recipes-myapps/wifi-auto/files
```
2. 建立service與.sh :
```
cd recipes-myapps/wifi-auto/files
```
```
gedit wifi-auto.service
```

加入以下內容 :
```
[Unit]
Description=WiFi Auto Connect Service
After=network.target

[Service]
Type=oneshot
ExecStart=/root/wifi-auto.sh
RemainAfterExit=true

[Install]
WantedBy=multi-user.target

```
```
gedit wifi-auto.sh
```

加入以下內容 :
```
#!/bin/sh

echo "This is Holystone demo" | tee /dev/ttyS0

```
3. 建立.bb將service加入rootfs並enabel :
```
cd ~/git/sam9x60_yocto/meta-mycustom/recipes-myapps/wifi-auto
```
```
gedit init.bb
```

加入以下內容 :
```
DESCRIPTION = "Init demo"
LICENSE = "CLOSED"

SRC_URI = "file://wifi-auto.service"

RDEPENDS:${PN} = "udev-rules-at91"

PR = "r2"

do_install() {
	install -d ${D}${systemd_unitdir}/system
	install -m 0644 ${WORKDIR}/wifi-auto.service ${D}${systemd_unitdir}/system/
}

inherit allarch systemd
FILES:${PN} += "${systemd_unitdir}/system/"

SYSTEMD_SERVICE:${PN} = "wifi-auto.service"
```
4. 建立.bb將.sh放進/root下 :
```
gedit wifi.bb
```

加入以下內容 :
```
SUMMARY = "Test file copy to rootfs"
LICENSE = "CLOSED"
SRC_URI = "file://wifi-auto.sh"

ROOT_HOME = "/root"

do_install() {
    install -D -m 0755 --target-directory=${D}${ROOT_HOME} ${WORKDIR}/wifi-auto.sh
}

FILES:${PN} += "${ROOT_HOME}"

COMPATIBLE_MACHINE = "(at91sam9|sama5)"
```

5. 建立microchip append install .bb :
```
gedit microchip-graphics-image.bbappend 
```

加入以下內容 :
```
IMAGE_INSTALL:append:sam9x60-curiosity = " wifi"
IMAGE_INSTALL:append:sam9x60-curiosity = " init"
```

6. 重新建構 :
```
cd ~/git/sam9x60_yocto/poky
```
```
source oe-init-build-env build-microchip 
```
```
MACHINE=sam9x60-curiosity bitbake microchip-graphics-image
```

