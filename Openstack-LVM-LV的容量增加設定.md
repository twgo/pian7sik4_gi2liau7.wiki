新增完volume後
```
pvcreate /dev/vdb # 新增(該volume名稱)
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