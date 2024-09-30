### 前提条件
rabbitmq 依赖 erlang 环境来运行，需要先erlang

### 下载 rabbitmq
* [rabbitmq下载地址](https://pan.baidu.com/s/1Wh0HIP0cfwleI6UgS4SpKw?pwd=ul1g)
* [erlang下载](https://pan.baidu.com/s/1MgR9_LIubhPYxAUoH2NRWw?pwd=19hc)

将下载的安装包上传到服务器根目录

```shell
ls /
# rabbitmq-server-3.8.11-1.el7.noarch.rpm erlang-23.2.3-1.el7.x86_64.rpm bin  boot  dev  etc  home  lib  lib64  media  mnt ...
```

将安装包移动到 /usr/local 目录下
```shell
mv /rabbitmq-server-3.8.11-1.el7.noarch.rpm /usr/local
mv /erlang-23.2.3-1.el7.x86_64.rpm /usr/local
```