### 下载 maven
* [官网下载](https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip)
* [百度网盘下载](https://pan.baidu.com/s/1RcFoOia94fFpELqnL1yW8A?pwd=uvx0)

### 开始安装
将 maven 安装在除 C 盘之外的位置，例如 D 盘

1、将安装包解压到 D 盘根目录

2、找到配置文件 settings.xml，进行修改

3、配置阿里云镜像源：找到 `mirrors` 标签，添加如下内容
```shell
<mirror>
  <id>alimaven</id>
  <name>aliyun maven</name>
  <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
  <mirrorOf>central</mirrorOf>        
</mirror>
```

4、配置本地仓库目录：找到 `settings` 标签，添加如下内容
```shell
<localRepository>D:\mavenRepository</localRepository>
```

### 设置环境变量
1、添加 “MAVEN_HOME” 环境变量，值为 maven 的安装目录

![1](https://github.com/user-attachments/assets/54288e4f-f731-4e5b-8c23-b2d7e396f4e2)

2、“Path” 环境变量添加值 “%MAVEN_HOME%\bin”

![2](https://github.com/user-attachments/assets/ddcf37c4-df84-45a7-bffb-45b3f155f782)

3、输入 “mvn -v”，显示版本信息代表设置成功

![3](https://github.com/user-attachments/assets/d3525247-60b1-43c7-9055-dc5b486bd646)


结束~~~