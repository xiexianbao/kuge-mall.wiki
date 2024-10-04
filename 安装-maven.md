### 下载 maven
* [官网下载](https://dlcdn.apache.org/maven/maven-3/3.9.9/binaries/apache-maven-3.9.9-bin.zip)
* [百度网盘下载](https://pan.baidu.com/s/1RcFoOia94fFpELqnL1yW8A?pwd=uvx0)

### 开始安装
1、将安装包解压到C盘以外的位置，例如 D 盘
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

结束~~~