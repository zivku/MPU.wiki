# STM32 L476RG

1. 下載STM32CubeMX : [下載連結](https://www.st.com/en/development-tools/stm32cubemx.html?sc=stm32cubemx)\
![1](https://github.com/zivku/MPU/blob/main/image/stm32/install_cube.png)

2. 下載keil : [下載連結](https://www.keil.com/download/product/)
![2](https://github.com/zivku/MPU/blob/main/image/stm32/install_keil.png)

3. 啟用STM32cube後，如下圖操作 :\
![3](https://github.com/zivku/MPU/blob/main/image/stm32/fw.png)

4. 選取所需型號的fw下載 : \
![4](https://github.com/zivku/MPU/blob/main/image/stm32/ver.png)

5. 在STM32cube路徑下,，選擇型號FW文件，在Example路徑下開啟所需專案。\
![5](https://github.com/zivku/MPU/blob/main/image/stm32/start.png)

# printf

1. 將發送字符指向debug\   
     
        int fputc(int ch, FILE *f)
        {
        HAL_UART_Transmit(&huart2, (uint8_t *)&ch, 1, 0xFFFF);
        return ch;
        }
2. 將接收字符指向debug\

        int fgetc(FILE *f)
        {
            uint8_t  ch;
            HAL_UART_Receive(&huart2, (uint8_t *)&ch, 1, 0xFFFF);
            return  ch;
        }
