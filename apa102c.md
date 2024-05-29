# APA-102-C

1. 下列表格定義了電氣特性，供電電壓為5V，而訊號高電位為0.7VDD，則必須為3.5V以上燈條才會認定為1碼，\
如使用控制器端只有3.3V，建議使用電平轉換電路(要注意截止頻率)。\
![1](https://github.com/zivku/MPU/blob/main/image/apa102c/7.png)

2. 下圖定義了，數據傳輸的格式 :\
- 起始 : 32bit的0碼\
- N LED : 32bit data\
- 結束 : 32bit的1碼\
![2](https://github.com/zivku/MPU/blob/main/image/apa102c/frame.png)

3. LED的資料格式包含 : \
(8bit的亮度，8bit藍色調，8bit綠色調，8bit紅色調)\
![3](https://github.com/zivku/MPU/blob/main/image/apa102c/led.png)

4. 8bit的亮度調節中，高3位為固定，所以只有0至31階的亮度變化\
![4](https://github.com/zivku/MPU/blob/main/image/apa102c/light.png)
