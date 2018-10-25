###解决方法一
  
  cp 时区进行覆盖[系统有很多乱七八招的时区] /etc/datetime什么鬼的目录
  cp /usr/share/zoneinfo/Asia/Shanghai    /etc/localtime  好像并不需要重启

###解决方法二
 
   ln -sf /usr/share/zoneinfo/Asia/Shanghai    /etc/localtime