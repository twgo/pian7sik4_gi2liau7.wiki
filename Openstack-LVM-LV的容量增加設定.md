另參考 https://hackmd.io/0P3FM0k2RsCx8X7dflNYJw#

在Openstack新增完volume後記下<volume path> 


```
sudo pvcreate /dev/vdb # 新增(該volume path)
sudo vgdisplay   # TO GET <VG Name> <Free PE> 
 
sudo vgextend <VG_Name> <volume path>
sudo vgdisplay # Get <Free PE> 
sudo lvdisplay # Get <LV Path> (/dev/ubuntu-vg/root)
sudo lvresize -l +<Free  PE> <LV Path>
sudo resize2fs  <LV Path>
``` 
done!

參考
https://ithelp.ithome.com.tw/articles/10080861