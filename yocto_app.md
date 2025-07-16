# Yocto將app放入rootfs並建立燒錄映像

##  前言

在進行本教學前，請先確認您已建立自己的 Yocto Layer。  
若尚未建立，建議先參考以下說明文件：
- 🔧 [Yocto - Linux Menuconfig 設定教學](https://github.com/zivku/MPU/wiki/yocto_linux_menuconfig)  
- 🌳 [Yocto - DTS 修改與驅動綁定說明](https://github.com/zivku/MPU/wiki/yocto_dts)

1. 建立放入app的recipe :