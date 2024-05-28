# S99demo

1.      cd buildroot-at91/output/target/etc/init.d/
![1](https://github.com/zivku/MPU/blob/main/image/init/path.png)

2.      vim S99demo
![2](https://github.com/zivku/MPU/blob/main/image/init/S99.png)

3. 增加:<br>
echo 68 > /sys/class/gpio/export<br>
echo out > /sys/class/gpio/PC4/direction<br>
echo 1 > /sys/class/gpio/PC4/value<br>
echo 7 > /sys/devices/platform/backlight/backlight/backlight/brightness<br>
cd root/lei<br>
printf "lei start"<br>
./lei<br>
註解:<br>
    start-stop-daemon -S -q -b -m -p /var/run/egt-launcher.pid \
                    --exec egt-launcher -- $LAUNCHER_ARGS
![3](https://github.com/zivku/MPU/blob/main/image/init/sh.png)

4. 回到buildroot-at91下重新make : 
![4](https://github.com/zivku/MPU/blob/main/image/init/make.png)

