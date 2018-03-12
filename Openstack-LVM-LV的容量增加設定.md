另參考 https://hackmd.io/0P3FM0k2RsCx8X7dflNYJw#

在Openstack新增完volume後記下<volume path>
```
pvcreate /dev/vdb # 新增(該volume path)
vgdisplay   # TO GET VG Name
 
vgextend VG_Name [new_disk_path]
vgdisplay # Get <Free PE> 
sudo lvdisplay # Get <LV Path>
lvresize -l +<Free  PE> <LV Path>
resize2fs  <LV Path>
``` 
done!

參考
https://ithelp.ithome.com.tw/articles/10080861