### 下载 nvm
* [github下载](https://github.com/coreybutler/nvm-windows/releases/download/1.1.12/nvm-setup.zip)
* [百度网盘下载](https://pan.baidu.com/s/17CoZ2UNoYVpT9uUO_T9ZIQ?pwd=a8hj)

### 开始安装
1、接受协议，点击“Next”

![1](https://github.com/user-attachments/assets/8ec65d6f-e5ea-4142-af5e-15a08ffe7489)

2、点击“Browse”，选择 nvm 安装目录

![2](https://github.com/user-attachments/assets/1d4dba54-0bf5-409b-a4ea-a642fe6219bb)

3、设置 nvm 安装目录，点击“Next”

![3](https://github.com/user-attachments/assets/7bbc7ab2-a3b0-4a7a-b94c-f72fdeb52c47)

4、点击“Browse”，选择 nodejs 安装目录

![4](https://github.com/user-attachments/assets/33b5e8f6-45d3-4bc3-b93b-af56f502ab7d)

5、设置 nodejs 安装目录，点击“Next”

![5](https://github.com/user-attachments/assets/0239032d-9774-426c-a3ed-66bc82a9d9e2)

6、点击“Install”

![6](https://github.com/user-attachments/assets/417ca35c-ad9c-48b1-be7b-3dfda8e4fa03)

7、点击“Finish”

![7](https://github.com/user-attachments/assets/d69f9690-2965-4f13-9569-0056da99ba7e)

8、在命令行输入 `nvm -v`，显示版本信息代表安装成功

![8](https://github.com/user-attachments/assets/4751d213-3373-4bcb-8d03-4a0b0a26c181)


### 安装 nodejs
```shell
# 安装 v20.8.0
nvm install 20.8.0

# 使用 v20.8.0
nvm use 20.8.0

# 设置 npm 镜像源
npm config set registry https://registry.npmmirror.com

# 启用 pnpm
corepack enable pnpm

# 验证
node -v
pnpm -v
```

