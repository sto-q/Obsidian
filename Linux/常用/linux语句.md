以下是Linux日常运维中最常用的命令分类总结，覆盖文件操作、进程管理、网络排查、权限设置、系统监控等核心场景。

---

## 一、文件和目录操作

|功能|命令|
|---|---|
|列出目录内容|`ls -la`|
|切换目录|`cd /path/to/dir`|
|查看当前路径|`pwd`|
|创建目录|`mkdir -p dir/subdir`|
|复制文件/目录|`cp -r source dest`|
|移动/重命名|`mv old new`|
|删除文件|`rm file`|
|删除目录|`rm -rf dir`|
|查找文件|`find / -name "*.log"`|
|查看文件内容|`cat file`|
|分页查看|`less file` 或 `more file`|
|查看文件前10行|`head -n 10 file`|
|查看文件后20行|`tail -n 20 file`|
|实时跟踪日志|`tail -f file.log`|

---

## 二、文本处理与搜索

|功能|命令|
|---|---|
|搜索关键字|`grep "keyword" file`|
|递归搜索目录|`grep -r "keyword" /path/`|
|统计行数/字数|`wc -l / -w / -c`|
|排序|`sort file`|
|去重|`uniq`|
|流编辑|`sed 's/old/new/g' file`|
|按列切割|`cut -d',' -f1,3 file.csv`|

---

## 三、进程与服务管理

|功能|命令|
|---|---|
|查看所有进程|`ps aux` 或 `ps -ef`|
|实时监控进程|`top` 或 `htop`|
|树形查看进程|`pstree`|
|杀进程（按PID）|`kill -9 PID`|
|杀进程（按名称）|`pkill nginx`|
|查看后台任务|`jobs`|
|后台运行|`nohup command &`|
|查看服务状态|`systemctl status service_name`|
|启动/停止服务|`systemctl start/stop/restart service_name`|
|开机自启|`systemctl enable service_name`|

---

## 四、磁盘与内存

|功能|命令|
|---|---|
|磁盘分区使用情况|`df -h`|
|目录大小|`du -sh /path`|
|各子目录大小|`du -h --max-depth=1`|
|内存使用|`free -h`|
|查看磁盘IO|`iostat -x 1`|

---

## 五、网络相关

|功能|命令|
|---|---|
|查看IP地址|`ip addr` 或 `ifconfig`|
|测试连通性|`ping -c 4 baidu.com`|
|查看端口监听|`ss -tlnp` 或 `netstat -tlnp`|
|查看路由表|`route -n`|
|DNS解析|`nslookup domain.com` 或 `dig domain.com`|
|下载文件|`wget url` 或 `curl -O url`|
|抓包分析|`tcpdump -i eth0 port 80`|

---

## 六、用户与权限

|功能|命令|
|---|---|
|查看当前用户|`whoami`|
|切换用户|`su - username`|
|sudo执行|`sudo command`|
|修改文件权限|`chmod 755 file`|
|修改文件所有者|`chown user:group file`|
|添加用户|`useradd username`|
|修改密码|`passwd username`|

---

## 七、压缩与归档

|功能|命令|
|---|---|
|打包并gzip压缩|`tar -czvf archive.tar.gz /path`|
|解压tar.gz|`tar -xzvf archive.tar.gz`|
|解压zip|`unzip file.zip`|
|压缩成zip|`zip -r archive.zip /path`|

---

## 八、系统信息

|功能|命令|
|---|---|
|内核版本|`uname -a`|
|发行版信息|`cat /etc/os-release`|
|CPU信息|`lscpu`|
|运行时间|`uptime`|
|查看系统日志|`journalctl -xe`|
|历史命令|`history`|

---

## 九、软件包管理

**CentOS/RHEL (yum)：**

```
yum install package      # 安装
yum remove package       # 卸载
yum search keyword       # 搜索
yum list installed       # 列出已安装
```

**Ubuntu/Debian (apt)：**

```
apt install package
apt remove package
apt search keyword
apt list --installed
```

---

## 十、实用组合技巧

```
# 实时监控nginx访问日志中的IP统计
tail -f access.log | awk '{print $1}' | sort | uniq -c

# 找出占用CPU最高的进程
ps aux --sort=-%cpu | head -10

# 查找大于100MB的文件
find / -type f -size +100M -exec ls -lh {} \;

# 批量重命名 .txt -> .bak
rename 's/\.txt$/.bak/' *.txt

# 查看端口被哪个进程占用
lsof -i :8080
```

---

