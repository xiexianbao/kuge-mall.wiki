### 下载 maven
* [官网下载](https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip)
* [百度网盘下载](https://pan.baidu.com/s/1RcFoOia94fFpELqnL1yW8A?pwd=uvx0)

### 开始安装
选择 maven 的安装位置，例如安装在D盘

1、将安装包移动到D盘根目录，并将安装包解压到D盘根目录

2、在C盘之外创建 maven 的本地仓库目录 例如 D:\mavenRepository

3、设置 maven 镜像源为阿里镜像源
```shell
<mirror>
  <id>alimaven</id>
  <name>aliyun maven</name>
  <url>http://maven.aliyun.com/nexus/content/groups/public/</url>
  <mirrorOf>central</mirrorOf>        
</mirror>
```

4、设置本地仓库为步骤2新建的目录
```shell
<localRepository>D:\mavenRepository</localRepository>
```

### 设置环境变量
1、添加“MAVEN_HOME”环境变量，值为 maven 的安装目录

![1](https://github.com/user-attachments/assets/54288e4f-f731-4e5b-8c23-b2d7e396f4e2)

2、“Path”环境变量添加值“%MAVEN_HOME%\bin”

![2](https://github.com/user-attachments/assets/ddcf37c4-df84-45a7-bffb-45b3f155f782)

3、输入“mvn -v”，显示版本信息代表设置成功

![3](https://github.com/user-attachments/assets/d3525247-60b1-43c7-9055-dc5b486bd646)


结束~~~