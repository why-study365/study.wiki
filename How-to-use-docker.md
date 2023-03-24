# 一、ubuntu配置

Mirror address：

```
华为云源，配置 Mirror address 为：https://repo.huaweicloud.com/ubuntu

阿里云源，配置 Mirror address 为：https://mirrors.aliyun.com/ubuntu
腾讯云源，配置 Mirror address 为：https://mirrors.cloud.tencent.com/ubuntu
清华大学源，配置 Mirror address 为：https://mirrors.tuna.tsinghua.edu.cn/ubuntu
```

禁用swap

```
# 禁用命令
sudo swapoff -a
# 启用命令
sudo swapon -a
# 查看交换分区的状态
sudo free -m

二、重新启动电脑，永久禁用Swap
# 把根目录文件系统设为可读写
sudo mount -n -o remount,rw /
# 用vi修改/etc/fstab文件，在swap分区这行前加 # 禁用掉，保存退出
vi /etc/fstab
i      #进入insert 插入模式
:wq   #保存退出
# 重新启动电脑，使用free -m查看分区状态
reboot
sudo free -m
```

## 2.手动分盘

```

```





# 二、配置[[java](https://www.oracle.com/java/technologies/downloads/#java8-windows)](https://www.oracle.com/java/technologies/downloads/#java8-windows)和[[maven](https://maven.apache.org/download.cgi)](https://maven.apache.org/download.cgi)

```
apt install openjdk-8-jdk

#解压文件
tar -xzvf + 文件名(.gz结尾)
unzip -d 要解压到的路径 rocketmq-all-5.0.0-source-release
unzip + 文件名(.zip借我)
#移动文件
mv 文件名/ /home/apps/jdk8
#配置环境
vi /etc/profile

#java_home
export JAVA_HOME=/home/apps/jdk8
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH


#maven_home
export MAVEN_HOME=/home/apps/apache-maven-3.5.4
export CLASSPATH=${MAVEN_HOME}/lib:$CLASSPATH
export PATH=${MAVEN_HOME}/bin:$PATH

#配置生效
source /etc/profile
#测试
echo $JAVA_HOME
mvn -v


#配置maven下载源
vim apache-maven-3.5.4/conf/settings.xml

<mirror>
  <id>aliyunmaven</id>
  <mirrorOf>*</mirrorOf>
  <name>阿里云公共仓库</name>
  <url>https://maven.aliyun.com/repository/public</url>
</mirror>

#验证远程仓库是否配置成功
mvn help:system
```



# 三、安装docker

```
#安装docker
apt install docker.io

#配置docker
#设置开机启动
systemctl enable docker
#查看docker状态
systemctl status docker
##添加docker到用户组
sudo groupadd docker
sudo usermod -aG docker + 用户名
#重启docker
systemctl restart docker
#使配置生效
newgrp - docker

#配置docker加速
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<-'EOF'
{
  "registry-mirrors": ["https://7ptx7gtx.mirror.aliyuncs.com"]
}
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```



## 3.0、docker和主机之前文件传输

```
##Docker容器向宿主机传送文件
docker cp container_id:<docker容器内的路径> <本地保存文件的路径>
例：docker cp 9678dfb3ca6f:opt/rocketmq-4.4.0/bin/tools.sh /home/apps

##宿主机向Docker容器传送文件
docker cp 本地文件的路径 container_id:<docker容器内的路径>
例：docker cp  /home/apps/tools.sh 9678dfb3ca6f:opt/rocketmq-4.4.0/bin
```



## 3.1、docker安装rocketmq

```
##### 配置java_home ####

docker pull rocketmqinc/rocketmq

##1、启动namesrv
docker run -d \
--restart=always \
--name rmqnamesrv \
--privileged=true \
-p 9876:9876  \
-v /home/apps/rocketmq/data/namesrv/logs:/root/logs \
-v /home/apps/rocketmq/data/namesrv/store:/root/store \
rocketmqinc/rocketmq \
sh mqnamesrv


##2、创建broker配置文件
vi /home/apps/rocketmq/conf/broker.conf

# 所属集群名称，如果节点较多可以配置多个
brokerClusterName = DefaultCluster
#broker名称，master和slave使用相同的名称，表明他们的主从关系
brokerName = broker-a
#0表示Master，大于0表示不同的slave
brokerId = 0
#表示几点做消息删除动作，默认是凌晨4点
deleteWhen = 04
#在磁盘上保留消息的时长，单位是小时
fileReservedTime = 10
#有三个值：SYNC_MASTER，ASYNC_MASTER，SLAVE；同步和异步表示Master和Slave之间同步数据的机制；
brokerRole = ASYNC_MASTER
#刷盘策略，取值为：ASYNC_FLUSH，SYNC_FLUSH表示同步刷盘和异步刷盘；SYNC_FLUSH消息写入磁盘后才返回成功状态，ASYNC_FLUSH不需要；
flushDiskType = ASYNC_FLUSH
# 设置broker节点所在服务器的ip地址
brokerIP1 = 192.168.125.132
# 磁盘使用达到95%之后,生产者再写入消息会报错 CODE: 14 DESC: service not available now, maybe disk full
diskMaxUsedSpaceRatio=80


##3、创建broker
docker run -d \
--restart=always \
--name rmqbroker \
--link rmqnamesrv:namesrv \
-p 10911:10911 -p 10909:10909 \
--privileged=true \
-v  /docker/rocketmq/data/broker/logs:/root/logs \
-v  /docker/rocketmq/data/broker/store:/root/store \
-v /home/apps/rocketmq/conf/broker.conf:/opt/docker/rocketmq/broker.conf \
-e "NAMESRV_ADDR=namesrv:9876" \
rocketmqinc/rocketmq sh mqbroker \
-c /opt/docker/rocketmq/broker.conf


##4、创建rockermq-console服务
docker run -d \
--restart=always \
--name rmqadmin \
-e "JAVA_OPTS=-Drocketmq.namesrv.addr=192.168.125.132:9876 \
-Dcom.rocketmq.sendMessageWithVIPChannel=false" \
-p 9999:8080 \
pangliang/rocketmq-console-ng


#### 使用topic报错 ####
## 方法一 ##
#1、进入jdk目录
/home/apps/jdk8/jre/lib/ext
#2、将sunjce_provider.jar 传入broker的lib目录

## 方法二 ##
#2、将 tools.sh目录映射出来


/opt/rocketmq-4.4.0/bin
```



## 3.2、docker安装MySQL

```shell
docker run -d \
--restart=always \
--name mysql \
-p 3306:3306 \
-v /home/apps/mysql/conf:/etc/mysql/conf.d \
-v /home/apps/mysql/data:/var/lib/mysql \
-e MYSQL_ROOT_PASSWORD=123456 \
mysql:5.7
 
查询库中的外键
SELECT
	TABLE_NAME,
	COLUMN_NAME,
	CONSTRAINT_NAME,
	REFERENCED_TABLE_NAME,
	REFERENCED_COLUMN_NAME 
FROM
	INFORMATION_SCHEMA.KEY_COLUMN_USAGE 
	
##MySQL配置文件	
## /etc/mysql/mysql.conf.d/mysqld.cnf
vim mysqld.cnf
[mysqld]
pid-file	= /var/run/mysqld/mysqld.pid
socket		= /var/run/mysqld/mysqld.sock
datadir		= /var/lib/mysql
#log-error	= /var/log/mysql/error.log
# By default we only accept connections from localhost
bind-address= 0.0.0.0
# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links=0
#0:大小写敏感;1:大小写不敏感（解决quartz表大小写问题）
lower_case_table_names=1
```



## 3.3、安装redis

```
#运行
docker run \
--restart=always \
-p 6379:6379 \
--name redis \
-v /home/apps/redis/myredis/myredis.conf:/etc/redis/redis.conf \
-v /home/apps/redis/myredis/data:/data \
-d redis

#使用cli
docker exec -it redis容器id redis-cli
```



## 3.4、 安装mongodb

```
docker run \
--name mongo \
--restart=always \
-p 27017:27017 \
-v /home/apps/mongodb/data:/data/db \
-v /home/apps/mongodb/backup:/data/backup \
-v /home/apps/mongodb/logs:/data/log \
-v /home/apps/mongodb/conf:/data/conf \
-d mongo
```



## 3.5、 安装neo4j

```
docker run -d \
--name neo4j \
-p 7474:7474 -p 7687:7687 \
-v /home/apps/neo4j/data:/data \
-v /home/apps/neo4j/logs:/logs \
-v /home/apps/neo4j/conf:/var/lib/neo4j/conf \
-v /home/apps/neo4j/import:/var/lib/neo4j/import \
--env NEO4J_AUTH=neo4j/880729 neo4j



#配置
# 修改第22行load csv时l路径，在前面加个#，可从任意路径读取文件
#dbms.directories.import=import
# 修改35行和36行，设置JVM初始堆内存和JVM最大堆内存
# 生产环境给的JVM最大堆内存越大越好，但是要小于机器的物理内存
dbms.memory.heap.initial_size=5g
dbms.memory.heap.max_size=10g
# 修改46行，可以认为这个是缓存，如果机器配置高，这个越大越好
dbms.memory.pagecache.size=10g
# 修改54行，去掉改行的#，可以远程通过ip访问neo4j数据库
dbms.connectors.default_listen_address=0.0.0.0
# 默认 bolt端口是7687，http端口是7474，https关口是7473，不修改下面3项也可以
# 修改71行，去掉#，设置http端口为7687，端口可以自定义，只要不和其他端口冲突就行
dbms.connector.bolt.listen_address=:7687
# 修改75行，去掉#，设置http端口为7474，端口可以自定义，只要不和其他端口冲突就行
dbms.connector.http.listen_address=:7474
# 修改79行，去掉#，设置http端口为7473，端口可以自定义，只要不和其他端口冲突就行
dbms.connector.https.listen_address=:7473
# 修改227行，去掉#，允许从远程url来load csv
dbms.security.allow_csv_import_from_file_urls=true
# 修改246行，允许使用neo4j-shell，类似于mysql 命令行之类的
dbms.shell.enabled=true
# 修改248行，去掉#，设置连接neo4j-shell的端口，一般都是localhost或者127.0.0.1，这样安全，其他地址的话，一般使用https就行
dbms.shell.host=127.0.0.1
# 修改250行，去掉#，设置neo4j-shell端口，端口可以自定义，只要不和其他端口冲突就行
dbms.shell.port=1337
# 修改254行，设置neo4j可读可写
dbms.read_only=false
# 设置JDK，若系统默认是jdk1.8及以上可以不需要设置
JAVA_HOME=/usr/java/jdk1.8.0_144
JRE_HOME=/usr/java/jdk1.8.0_144/jre


##修改neo4j密码
CALL dbms.changePassword('U4tmN2R*gf3k');
```

## 3. 安装 kafka

```
docker network create app-tier --driver bridge

docker run -d --name zookeeper-server \
    --network app-tier \
    -e ALLOW_ANONYMOUS_LOGIN=yes \
    bitnami/zookeeper:latest

docker run -d --name kafka-server \
    --network app-tier \
    -p 9092:9092 \
    -e ALLOW_PLAINTEXT_LISTENER=yes \
    -e KAFKA_CFG_ZOOKEEPER_CONNECT=zookeeper-server:2181 \
    -e KAFKA_CFG_ADVERTISED_LISTENERS=PLAINTEXT://192.168.125.131:9092 \
    bitnami/kafka:latest


docker run -d --name kafka-map \
    --network app-tier \
    -p 9001:8080 \
    -v /opt/kafka-map/data:/home/apps/kafka-map/data \
    -e DEFAULT_USERNAME=admin \
    -e DEFAULT_PASSWORD=admin \
    --restart always dushixiang/kafka-map:latest

##mysql
[mysqld]
# 设置3306端口
port=3306
# 设置mysql的安装目录
basedir=D:\Environment\database\mysql-5.7.28
# 设置mysql数据库的数据的存放目录
datadir=D:\Environment\database\mysql-5.7.28\data
# 允许最大连接数
max_connections=200
# 允许连接失败的次数。这是为了防止有人从该主机试图攻击数据库系统
max_connect_errors=10
# 服务端使用的字符集默认为UTF8
character-set-server=utf8
# 创建新表时将使用的默认存储引擎
default-storage-engine=INNODB
# 默认使用“mysql_native_password”插件认证
default_authentication_plugin=mysql_native_password

[mysql]
# 设置mysql客户端默认字符集
default-character-set=utf8
[client]
# 设置mysql客户端连接服务端时默认使用的端口
port=3306
default-character-set=utf8
```

# 四、Dockerfile

1.编写Dockerfile

![Dockerfile-1](imgs/Dockerfile-1.jpg)

2.构建镜像

![Dockerfile-2](imgs/Dockerfile-2.jpg)

3.启动构建好的镜像

![Dockerfile-3](imgs/Dockerfile-3.jpg)

4.创建网络，并向网络内添加设备

![Dockerfile-4](imgs/Dockerfile-4.jpg)





# [[docker使用StarryFrp](https://doc.starryfrp.com/#/frpc/usage/docker)](https://doc.starryfrp.com/#/frpc/usage/docker)

```
#1.查看bridge 的ip
ip addr show docker0
172.17.0.1

#2.新建隧道
ip poort（需要暴露的服务的端口（如neo4j:7474和7687,需要创建两个隧道，即：启动两个Frp服务））

#3.启动frp-修改启动命令，添加名称

例（neo4j）：
7474和7687需要启动两个服务，
通过查看日志输出的地址为对应端口可用的地址

```

```
docker run -d \
--restart=always \
--name mysql-o-3306 \
starryfrp/frpc:22.5.13 -f 3f5dae1f9c0a313d7f6b7c2ce71821e8:50357
```