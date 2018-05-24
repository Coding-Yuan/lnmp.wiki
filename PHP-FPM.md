# 下载编译安装php-fpm

### 首先安装依赖

`yum install -y gcc gcc-c++ libxml2 libxml2-devel autoconf libjpeg libjpeg-devel libpng libpng-devel freetype freetype-devel  zlib zlib-devel glibc glibc-devel glib2 glib2-devel`

### PHP官网(php.net)下载php5.6版本

**wget方式下载， -O重命名为php-5.6.tar.gz**

`wget http://cn2.php.net/get/php-5.6.36.tar.gz/from/this/mirror -O php-5.6.tar.gz`

**解压**

`tar -zxvf php-5.6.tar.gz`

### 进入解压的目录，编译配置检查

`./configure --prefix=/usr/local/php56 --enable-fpm  --with-pdo-mysql --enable-mbstring --with-gd`

### 构建

`make`

### 安装

`make install`
