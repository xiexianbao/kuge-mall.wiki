### 下载 redis 7.4.0
* [github下载](https://github.com/redis/redis/releases/tag/7.4.0)
* [百度网盘下载](https://pan.baidu.com/s/1X-tECetuW0qzIl2vFsRVcA?pwd=z90z)

### 开始安装

将下载的安装包上传到服务器根目录

```shell
ls /
# redis-7.4.0.tar.gz bin  boot  dev  etc  home  lib  lib64  media  mnt ...
```

将安装包移动到 /usr/local 目录下
```shell
mv /redis-7.4.0.tar.gz /usr/local
```

将安装包解压
```shell
# 进入 /usr/local
cd /usr/local

# 开始解压
tar -zxvf redis-7.4.0.tar.gz

# 将解压出来的文件重名为 redis
mv redis-7.4.0 redis
```

编译
```shell
# 进入 redis 目录
cd redis

# 安装 gcc
yum install gcc-c++

# 编译 redis
make

# 安装 redis
make PREFIX=/usr/local/redis install
```

调整配置
```shell
# 1、编辑配置文件
vim redis.conf

# 2、使 redis 后台运行，将 daemonize 设置为 yes
daemonize yes

# 3、允许远程连接，将 protected-mode 设置为 no，注释掉 bind 127.0.0.1
protected-mode no
# bind 127.0.0.1
```

将 redis 命令复制到 /usr/bin 目录，以便直接使用
```shell
cp /usr/local/redis/bin/redis-server /usr/bin/redis-server
cp /usr/local/redis/bin/redis-cli /usr/bin/redis-cli
```

运行
```shell
# 启动服务
redis-server /usr/local/redis/redis.conf

# 本地连接
redis-cli
# 出现如下内容代表连接成功
# 127.0.0.1:6379> 
```

开放6379端口，以便可以远程连接
```shell
firewall-cmd --permanent --zone=public --add-port=6379/tcp
firewall-cmd --reload
```

远程连接

![redis连接](https://github.com/user-attachments/assets/1d41cab3-16a1-4c43-a1ba-f327a97a03b4)

连接成功

![image](https://github.com/user-attachments/assets/8e0e057d-d794-4c91-842d-50621c1735c3)
