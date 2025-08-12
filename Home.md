# 以下是编译此固件遇到的系列问题的解决办法
* 晶晨宝盒无法写入EMMC 可以在终端输入 /root/install-to-emmc.sh no 99 meson-gxl-s905d-phicomm-n1.dtb：s905d：u-boot-n1.bin ext4
* DNS解析故障（已修复 解决过程可以[参考](https://wej.cc/142.html)）<br>
大概故障原因是：DNS解析是用/tmp/resolv.conf 而接口设置的DNS写入的在/tmp/resolv.conf.auto