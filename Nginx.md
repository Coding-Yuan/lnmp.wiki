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






