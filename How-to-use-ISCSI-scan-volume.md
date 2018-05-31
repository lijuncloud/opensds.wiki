##  What is ISCSI?
   百度百科：https://baike.baidu.com/item/iSCSI/2169135?fr=aladdin    
   ISCSI技术：https://blog.csdn.net/qq_33932782/article/details/77187868
##  Why should us focus on it?
   after create attachment && delete attachment,we should check the volume if attachment/desattachment success,we can't just judge it by the result of API,Now ,I'll tell you how to use SCSI scan the volume to check the volume is operate success.
## Environment
   Linux version 4.4.0-62-generic (buildd@lcy01-30) 
   (gcc version 5.4.0 20160609 (Ubuntu 5.4.0-6ubuntu1~16.04.4) ) #83-Ubuntu SMP Wed Jan 18 14:10:15 UTC 2017
#  iscsiadm basic operate
##  install chkconfig
        chkconfig命令属于readhat第linux系统的命令,如果系统属debina系如ubuntu是没有这个命令的,
       如果系统属于readhat系（如centos）还是没有这个命令，因此需要单独安装
### install sysv-rc-conf
          sudo apt install sysv-rc-conf
    uninstall:
         sudo apt autoremove sysv-rc-conf
### link chkconfig
          cp /usr/sbin/sysv-rc-conf /usr/sbin/chkconfig
### test-action chkconfig command
         chkconfig
   ##  iscsiadm operate
### find target
          默认情况下，iscsi发起方和目标方之间通过端口3260连接。我虚拟机的IP是10.10.3.156，运行下列命令：
            chkconfig iscsi on
            chkconfig iscsi --list （查看ISCSI启动状态）
            iscsiadm -m discovery -t sendtargets -p 10.10.3.156:3260(可以不带IP)
          执行结果（我已经创建了两个attachment,最后为卷ID）:
            10.10.3.156:3260,1 iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0
            10.10.3.156:3260,1 iqn.2017-10.io.opensds:d16a3414-efb9-4d69-b73d-0b8b2c881f18
          此时找到并拥有了两个目标（target）：10.10.3.156:3260,1 iqn.2017-10.io.opensds:raid 被发现的目标也叫做节点
### Login the target
          For Example above：
          iscsiadm -m node –T 10.10.3.156:3260,1 iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0 -l
          注意:
          如果要在系统启动时自动登入：
          iscsiadm -m node –T iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0 -p 10.10.3.156:3260 --op update -n node.startup -v automatic
          执行结果:
           Logging in to [iface: default, target: iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0, 
           portal: 10.10.3.156,3260] (multiple)
           Login to [iface: default, target: iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0, 
           portal: 10.10.3.156,3260] successful.
### View login session
    iscsiadm -m session
### show Disk Info
    使用fdisk -l命令查询已经挂载到系统中的盘符
    fdisk -l|grep Disk  

    部分结果信息(/dev/sdb即为连接的iscsi存储设备)：
    Disk /dev/mapper/ubuntu--vg-root: 102.1 GiB, 109592969216 bytes, 214048768 sectors
    Disk /dev/mapper/ubuntu--vg-swap_1: 8 GiB, 8589934592 bytes, 16777216 sectors
    Disk /dev/mapper/cryptswap1: 8 GiB, 8589410304 bytes, 16776192 sectors
    Disk /dev/mapper/opensds--volumes--default-volume--d16a3414--efb9--4d69--b73d--0b8b2c881f18: 1 GiB, 1073741824 bytes, 
         2097152 sectors
    Disk /dev/mapper/opensds--volumes--default-volume--d3a3059d--7e31--4093--8c44--391528e748b0: 1 GiB, 1073741824 bytes, 
         2097152 sectors
    Disk /dev/sdb: 1 GiB, 1073741824 bytes, 2097152 sect

### Login out the Target
    iscsiadm -m node –T iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0 -p 10.10.3.156:3260 -u
    or
    iscsiadm -m node –T 10.10.3.156:3260,1 iqn.2017-10.io.opensds:d3a3059d-7e31-4093-8c44-391528e748b0 -u
###show target 
    iscsiadm -m node sendtargets 
    or
    iscsiadm -m node
###remove target
    iscsiadm -m node -o delete -T iqn.2005-03.com.max -p 192.168.0.4:3260
# refer info
     Linux——iscsiadm基本用法：https://blog.csdn.net/u012627502/article/details/42239429