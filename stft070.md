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