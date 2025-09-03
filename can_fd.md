## 以buildroot環境ATSAMA5D27 SOM為例啟用MCP251xFD


# linux4.19版本參考以下 :  
- [dts連結](https://github.com/zivku/MPU/blob/main/CAN_FD/mcp251xfd/linux-4.19/at91-sama5d27_som1_ek.dts)
- [driver連結](https://github.com/zivku/MPU/blob/main/CAN_FD/mcp251xfd/linux-4.19/mcp25xxfd)

# linux6.1版本以上參考以下 :  
- [dts連結](https://github.com/zivku/MPU/blob/main/CAN_FD/mcp251xfd/linux-6.1/at91-sama5d27_som1_ek.dts)
- [driver連結](https://github.com/zivku/MPU/blob/main/CAN_FD/mcp251xfd/linux-6.1/mcp251xfd)

# 應用指令
1. 啟用can :
```
 ip link set can0 up type can bitrate 500000 dbitrate 2000000 fd on
```
```
 ip link set can0 up
```

2. CAN FD送出命令 :
```
cansend can0 123##1122334455667788
```

3. CAN送出命令 :
```
cansend can0 123#1122334455667788
```

4. 接收命令 :
```
candump can0
```
