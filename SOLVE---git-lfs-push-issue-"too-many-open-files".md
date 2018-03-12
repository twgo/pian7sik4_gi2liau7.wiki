`ulimit -n 1048576`
to solve it

注意 host 與 docker 內都要調

`docker exec -it <container id> sh # 入內調ulimit`

#### REF 
- http://blog.csdn.net/Lostyears/article/details/62425105
- http://smilejay.com/2016/06/centos-7-systemd-conf-limits/
- https://support.sonatype.com/hc/en-us/articles/213465218-The-nexus-log-file-is-full-of-too-many-open-files-exceptions-how-can-I-fix-this-