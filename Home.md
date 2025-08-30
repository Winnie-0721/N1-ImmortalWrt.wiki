# 以下是编译此固件中遇到一系列问题的解决办法
* 晶晨宝盒无法写入EMMC 可以在终端输入 /root/install-to-emmc.sh no 99 meson-gxl-s905d-phicomm-n1.dtb：s905d：u-boot-n1.bin ext4
* DNS解析故障（已修复 解决过程可以[参考](https://wej.cc/142.html)）<br>
大概故障原因是：DNS解析是用/tmp/resolv.conf 而接口设置DNS /tmp/resolv.conf.auto
* docker出现网络问题 可以尝试换回iptables 换回步骤如下<br>
1.将docker停止<br>
2.将/etc/init.d/下的dockerd.bak dockerman.bak后缀删除并替换<br>
3.将/etc/config/下的dockerd文件打开 option iptables 这项改为true 并重启docker<br>