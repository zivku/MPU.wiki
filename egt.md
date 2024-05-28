# egt Makefile

1.      cd buildroot-at91/output/build/egt-1.7/examples
![1](https://github.com/zivku/MPU/blob/main/image/egt/path.png)

2.      vim Makefile.am
![2](https://github.com/zivku/MPU/blob/main/image/egt/makefile.png)

3. 新增example方法:<br>
![3](https://github.com/zivku/MPU/blob/main/image/egt/creat.png)
![4](https://github.com/zivku/MPU/blob/main/image/egt/creat2.png)

4.      mkdir lei
![5](https://github.com/zivku/MPU/blob/main/image/egt/mkdir.png)

5.      cp lei

6.      cp -r /mnt/share/lei1219/dir1221/* .
    複製需編譯檔案至lei中<br>
![6](https://github.com/zivku/MPU/blob/main/image/egt/cp.png)

7.      cp ..

8.      make
    回到example路徑下make<br>
![7](https://github.com/zivku/MPU/blob/main/image/egt/make.png)

9.      cd lei
    生成名為lei的執行檔<br>
![8](https://github.com/zivku/MPU/blob/main/image/egt/end.png)