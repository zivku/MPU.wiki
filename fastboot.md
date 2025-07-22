# 基於buildroot環境ATSAMA5D27 SOM快速開機教學

1. 觀察自己buildroot環境下的at91bootstrap版本，決定下載的at91bootstrap版本 :
```
git clone https://github.com/linux4sam/at91bootstrap.git -b v4.0.9
```
```
cd at91bootstrap
```
```
make sama5d27_som1_eksd_uboot_defconfig
```
```
make menuconfig
```
2. 按照以下進行參數修改 :  
```
Next Software Type --->
    (X) Linux Kernel    
```
![1](https://github.com/zivku/MPU/blob/main/fastboot/image/next_type.png)
--
```
(zImage) Next Software Image File Name
```
![2](https://github.com/zivku/MPU/blob/main/fastboot/image/next_image.png)
--
```
Kernel Image Storage Setup --->
```
![3](https://github.com/zivku/MPU/blob/main/fastboot/image/bootcmd.png)
--
```
Kernel Image Storage Setup --->
    Flattened Device Tree --->
```
![4](https://github.com/zivku/MPU/blob/main/fastboot/image/device_tree.png)


