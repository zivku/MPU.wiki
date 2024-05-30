# 通訊參數

1. LED是UART通訊界面，通訊參數如下表 :\
![1](https://github.com/zivku/MPU/blob/main/image/led/protocol.png)

# 通訊格式

1. 通訊標準格式如下所示 : \
![2](https://github.com/zivku/MPU/blob/main/image/led/wirte.png)

2. 其中data1定義了icon點亮的位置 : \
![3](https://github.com/zivku/MPU/blob/main/image/led/data1.png)
![4](https://github.com/zivku/MPU/blob/main/image/led/icon.png)

3. data2與data3的七段顯示則是依下表位元定義，而cmd則是代表點亮的位數 : \
![5](https://github.com/zivku/MPU/blob/main/image/led/data2.png)

4. data2與data3的具體位元點亮位置如下圖 : \
![6](https://github.com/zivku/MPU/blob/main/image/led/led.png)