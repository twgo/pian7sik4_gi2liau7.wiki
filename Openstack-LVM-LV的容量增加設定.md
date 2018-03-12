新增完volume後
```
pvcreate /dev/vdb # 新增(該volume名稱)
vgdisplay   # TO GET VG Name
 
vgextend VG_Name [new_disk_path]
vgdisplay #確認擴充
``` 
done!

參考
https://ithelp.ithome.com.tw/articles/10080861