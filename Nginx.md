# 安装nginx
首先安装nginx的依赖

`yum install gcc gcc-c++ openssl openssl-devel cyrus-sasl-md5`


在root目录下创建**software**目录（用于存放安装包，方便查找）

`mkdir ~/software`
### 下载nginx源码包
nginx官网下载稳定版本 http://nginx.org 

`wget http://nginx.org/download/nginx-1.14.0.tar.gz`

无wget软件的 `yum -y install wget`

解压下载好的安装包

`tar -zxvf nginx-1.14.0.tar.gz`

进入目录

`cd nginx-1.14.0`

### 编译配置和环境检查

`./configure --prefix=/usr/local/nginx --with-http_ssl_module

**其中 --prefix= 为安装目录, 后面是一些模块扩展**

### 开始编译构建

`make`

### 安装

`make install`

### 查看是否安装成功

**启动**

`/usr/local/nginx/sbin/nginx`

**查看nginx进程是否启动**

`[root@bogon nginx-1.14.0]# ps -e | grep nginx` <br>
 `6083 ?        00:00:00 nginx` <br>
 `6084 ?        00:00:00 nginx`



### 访问测试（vm虚拟机搭建的linux，访问不了时关闭防火墙`iptable -F`）

IP地址访问

**Welcome to nginx!**

If you see this page, the nginx web server is successfully installed and working. Further configuration is required.

For online documentation and support please refer to nginx.org.
Commercial support is available at nginx.com.

Thank you for using nginx.

### 安装成功

## nginx加入到开机自动启动

**编辑启动脚本**

`vi /etc/rc.local`

添加启动命令即可

`/usr/local/nginx/sbin/nginx -c /usr/local/nginx/conf/nginx.conf &`

保存退出`：wq`， 重启系统`init 6`

重新连接到服务器后 查看nginx的进程，以下说明安装成功了。

`[root@bogon ~]# ps -e | grep nginx` <br>
 `1029 ?        00:00:00 nginx` <br>
 `1030 ?        00:00:00 nginx` <br>

### 将nginx添加到环境变量中

`vi /etc/profile`

添加75行的内容

```
 65 for i in /etc/profile.d/*.sh ; do
 66     if [ -r "$i" ]; then
 67         if [ "${-#*i}" != "$-" ]; then
 68             . "$i"
 69         else
 70             . "$i" >/dev/null
 71         fi
 72     fi
 73 done
 74 
 75 export PATH="$PATH:/usr/local/nginx/sbin:"
 76 
 77 unset i
 78 unset -f pathmunge
```

### 更行环境

`source /etc/profile`
