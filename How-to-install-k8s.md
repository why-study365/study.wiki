# [[Ubuntu20.04安装基于docker的最新版K8sv1.25.4版本](https://www.cnblogs.com/guangdelw/p/16967841.html)](https://www.cnblogs.com/guangdelw/p/16967841.html)

**ubuntu查看 性能利用率：**htop

## linux常用命令

### 1.scp

1. 复制文件

   1. 将本地文件拷贝到远程：scp 文件名 用户名@计算机IP或者计算机名称:远程路径

      ```
      scp /root/install.* root@192.168.1.12:/usr/local/src
      ```

   2. 从远程将文件拷回本地：scp 用户名@计算机IP或者计算机名称:文件名  本地路径

      ```
      scp root@192.168.1.12:/usr/local/src/*.log /root/
      ```

2. 复制文件夹（目录）：

   1. 将本地文件夹拷贝到远程：scp -r 目录名 用户名@计算机IP或者计算机名称:远程路径

      ```
      scp -r /home/test1 zhidao@192.168.0.1:/home/test2 
      ```

   2. 从远程将文件夹拷回本地

      ```
      scp  -r zhidao@192.168.0.1:/home/test2 /home/test1
      ```

### 2.lrzsz

1. 安装：apt install lrzsz
2. rz 上传
3. sz 下载

## 一、基础环境

| 主机名 | 配置  | 角色   | 系统版本    | IP             |
| ------ | ----- | ------ | ----------- | -------------- |
| master | 2核4G | master | Ubuntu22.04 | 192.168.74.131 |
| node-0 | 2核4G | worker | Ubuntu22.04 | 192.168.74.132 |
| nede-1 | 2核4G | worker | Ubuntu22.04 | 192.168.74.133 |



## 二、系统初始化配置（全部机器）

**注意：集群内的主机都要执行**

### 2.1、定义hostname名

```
hostnamectl --static set-hostname master
hostnamectl --static set-hostname node0
hostnamectl --static set-hostname node1
```



### 2.2、配置免密互信

1. 确保AB两台服务器都安装了sshd服务

   ```bash
   $ sudo service sshd status 
   $ sudo apt-get install -y openssh-server
   ```

2. 在sshd_config文件中允许root账号远程登录

   ```bash
   # 修改root用户登录权限
   $ vim /etc/ssh/sshd_config
   #将PermitRootLogin设为yes
   $ PermitRootLogin yes
   # 保存退出
   
   # 重启ssh服务
   $ service sshd restart
   ```

3. AB两台主机生成公钥和私钥

   ```bash
   # 公钥和私钥在此目录下
   $ cd ~/.ssh
   # 查看是否有id_rsa.pub文件
   # 如果没有，则使用以下命令生成新的密钥对
   $ ssh-keygen -t rsa
   ```

4. 将A主机的公钥id_rsa.pub内容，复制到本机和B主机的~/.ssh/authorized_keys里

   ```
   
   ```

5. 测试

   ```
   ssh ip
   ```



### 2.3、配置本地域名解析

```bash
$ cat << EOF >>/etc/hosts
192.168.74.131 master
192.168.74.132 node0
192.168.74.133 node1
EOF
```



### 2.4、设置内核参数

```bash
$ cat >> /etc/sysctl.conf <<EOF
vm.swappiness = 0
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
net.bridge.bridge-nf-call-ip6tables = 1
EOF
#加载模块
$ modprobe  br_netfilter
#让配置生效
$ sysctl -p
```



### 2.5、关闭系统的交换分区swap

```bash
# 把根目录文件系统设为可读写
$ sudo mount -n -o remount,rw /
# 用vi修改/etc/fstab文件，在swap分区这行前加 # 禁用掉，保存退出
$ vi /etc/fstab
$ i      #进入insert 插入模式
$ :wq   #保存退出
# 重新启动电脑，使用free -m查看分区状态
$ reboot
$ sudo free -m
```



### 2.6、安装docker

**注意：集群内的主机都要执行**

```bash
$ apt update
$ apt -y install docker.io
$ cat > /etc/docker/daemon.json <<EOF
{
"registry-mirrors": [
"https://docker.mirrors.ustc.edu.cn",
"https://hub-mirror.c.163.com",
"https://reg-mirror.qiniu.com",
"https://registry.docker-cn.com",
"https://7ptx7gtx.mirror.aliyuncs.com"
],
 "exec-opts": ["native.cgroupdriver=systemd"] 
}
EOF
$ systemctl restart docker.service
$ docker info


# 配置docker
# 1.设置开机启动
$ systemctl enable docker
# 2.查看docker状态
$ systemctl status docker
# 3.添加docker到用户组
$ sudo groupadd docker
$ sudo usermod -aG docker + 用户名
# 4.重启docker
$ systemctl restart docker
# 5.使配置生效
$ newgrp - docker
```



### 2.7、安装k8s必要软件

#### 2.7.1、**注意：集群内的主机都要执行**

```bash
# 注意：命令一起执行，否则提示找不到

apt-get update && apt-get install -y apt-transport-https
curl https://mirrors.aliyun.com/kubernetes/apt/doc/apt-key.gpg | apt-key add - 
cat <<EOF >/etc/apt/sources.list.d/kubernetes.list
deb https://mirrors.aliyun.com/kubernetes/apt/ kubernetes-xenial main
EOF
apt-get update
apt-get install -y kubelet kubeadm kubectl
```

#### 2.7.2、设置k8s自启动：systemctl enable kubelet

#### 2.7.3、配置非root用户使用k8s（todo）



### 2.8、安装 cri-dockerd

**注意：集群内的主机都要执行**

Kubernetes自v1.24移除了对docker-shim的支持，而Docker Engine默认又不支持CRI规范，因而二者将无法直接完成整合。

为此，Mirantis和Docker联合创建了cri-dockerd项目，用于为Docker Engine提供一个能够支持到CRI规范的垫片，从而能够让Kubernetes基于CRI控制Docker 。

项目地址：https://github.com/Mirantis/cri-dockerd/releases

cri-dockerd项目提供了安装包
 ![img](https://img2023.cnblogs.com/blog/2908207/202212/2908207-20221209004008256-1907162972.png)

> Ubuntu有三个版本，分别是bionic、focal、jammy
>
> 分别代表不同的大版本
>
> - 22.04：jammy
> - 20.04：focal
> - 18.04：bionic
> - 16.04：xenial
> - 14.04：trusty

#### 2.8.1、下载和安装

```bash
$ wget https://github.com/Mirantis/cri-dockerd/releases/download/v0.3.1/cri-dockerd_0.3.1.3-0.ubuntu-jammy_amd64.deb
#安装
$ dpkg -i ./cri-dockerd_0.3.1.3-0.ubuntu-jammy_amd64.deb
```

#### 2.8.2、配置 cri-dockerd

从国内 cri-dockerd 服务无法下载 k8s.gcr.io上面相关镜像,导致无法启动,所以需要修改cri-dockerd 使用国内镜像源

```bash
# 修改配置文件，设置国内镜像源
$ sed -ri 's@^(.*fd://).*$@\1 --pod-infra-container-image registry.aliyuncs.com/google_containers/pause@' /usr/lib/systemd/system/cri-docker.service
# 重启
$ systemctl daemon-reload && systemctl restart cri-docker
```

![img](https://img2023.cnblogs.com/blog/2908207/202212/2908207-20221209003912791-1318209441.png)

## 三、在master节点上初始化（master）

**只需要在一个master节点上执行就可以了，worker节点不需要执行**

```bash
$ kubeadm init --control-plane-endpoint="192.168.74.128"  \
--kubernetes-version=init  \
--pod-network-cidr=10.244.0.0/16 \
--service-cidr=10.96.0.0/12 \
--token-ttl=0 \
# 区别于1.23及之前的版本，一定要加上下面这行，指定容器运行时
--cri-socket unix:///run/cri-dockerd.sock \
--image-repository registry.aliyuncs.com/google_containers \
--upload-certs

# pod-network-cidr 地址换成master的ip
# kubernetes-version 换成自己安装的版本
$ kubeadm init --control-plane-endpoint="192.168.74.131"  \
--kubernetes-version=v1.26.1 \
--pod-network-cidr=10.244.0.0/16 \
--service-cidr=10.96.0.0/12 \
--token-ttl=0 \
--cri-socket unix:///run/cri-dockerd.sock \
--image-repository registry.aliyuncs.com/google_containers \
--upload-certs
```

出现下面的情况，就表明初始化成功（***注意：复制下成功的日志，日志中有添加node节点和master节点的语句***）

```bash
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

#### 成功后执行 ####
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

#### 添加master节点（多集群使用） ####
You can now join any number of the control-plane node running the following command on each as root:

  kubeadm join 192.168.74.131:6443 --token 96lzza.79d0gk4cpfj4pu95 \
	--discovery-token-ca-cert-hash sha256:e52ddad03afe2c62d57cfbdce1ee11073c7e17688d8b76a0ee4f48e1373c769c \
	--control-plane --certificate-key bce66e56a8cb8cc636cde36dc3d55fcef557304c5b2eb4e55a6781fc1d726866

Please note that the certificate-key gives access to cluster sensitive data, keep it secret!
As a safeguard, uploaded-certs will be deleted in two hours; If necessary, you can use
"kubeadm init phase upload-certs --upload-certs" to reload certs afterward.

#### 添加node节点（必须添加（用于指定docker）：--cri-socket unix:///run/cri-dockerd.sock）
Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.74.131:6443 --token 96lzza.79d0gk4cpfj4pu95 \
	--discovery-token-ca-cert-hash sha256:e52ddad03afe2c62d57cfbdce1ee11073c7e17688d8b76a0ee4f48e1373c769c 
```

按照提示要求，创建配置文件目录以及复制配置文件

```bash
# 下列命令可以一起执行
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

## 四、加入worker节点（node）

**在worker节点上执行**

```bash
kubeadm join 192.168.74.131:6443 --token 96lzza.79d0gk4cpfj4pu95 \
	--discovery-token-ca-cert-hash sha256:e52ddad03afe2c62d57cfbdce1ee11073c7e17688d8b76a0ee4f48e1373c769c --cri-socket unix:///run/cri-dockerd.sock
```

> 注意，一定要加上**--cri-socket unix:///run/cri-dockerd.sock**
>
> 指定容器运行时
>
> 添加节点报错：error execution phase kubelet-start: error uploading crisocket: Unauthorized  =》 执行：kubeadm reset --cri-socket unix:///run/cri-dockerd.sock 后再执行加入节点

执行完成，查看节点

```bash
$ kubectl get cs
Warning: v1 ComponentStatus is deprecated in v1.19+
NAME                 STATUS    MESSAGE                         ERROR
scheduler            Healthy   ok                              
controller-manager   Healthy   ok                              
etcd-0               Healthy   {"health":"true","reason":""} 

$ kubectl get nodes 
NAME     STATUS     ROLES           AGE   VERSION
master   NotReady   control-plane   11m   v1.25.4
node     NotReady   <none>          10m   v1.25.4

此时status 显示为 NotReady（因为为安装网络组件calico）
```



## 五、在node节点执行kubectl命令（node）

1. 将master节点中的/etc/kubernetes目录下的admin.conf文件上传到node节点的 /etc/kubernetes目录下

   ```
   scp /etc/kubernetes/admin.conf root@172.22.150.157:/etc/kubernetes
   scp /etc/kubernetes/admin.conf root@172.22.159.164:/etc/kubernetes
   ```

2. 在node节点中配置环境变量，并生效，依次执行如下命令

   ```
   echo "export KUBECONFIG=/etc/kubernetes/admin.conf" >> ~/.bash_profile
   source ~/.bash_profile
   ```

3. 执行kubectl命令验证，kubectl version，可以看到能成功执行kubectl命令



## 六、加入master节点（单节点集群不需要）

因为这里只是单master集群，所以不需要加入master节点，如果有需要可以按照如下的方法加入

在其他两个master节点上，接入主节点

用的是第一个master节点初始化时输出的另一个证书

也就是这部分

```bash
  kubeadm join 192.168.74.128:6443 --token 6b8nk7.atevs49g6nsig4iu \
	--discovery-token-ca-cert-hash sha256:85a1d856aa6dc4e61eccd29de17cffc6b75039a08cd6e06e2274e59d62df9ac0 \
	--control-plane --certificate-key f16ae2bd83c216bd8f94cac484c42290fe1486f2170429367e6955d95fe646b7
```

出现这个，就表示加入完成

```bash
This node has joined the cluster and a new control plane instance was created:

* Certificate signing request was sent to apiserver and approval was received.
* The Kubelet was informed of the new secure connection details.
* Control plane label and taint were applied to the new node.
* The Kubernetes control plane instances scaled up.
* A new etcd member was added to the local/stacked etcd cluster.

To start administering your cluster from this node, you need to run the following as a regular user:

	mkdir -p $HOME/.kube
	sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
	sudo chown $(id -u):$(id -g) $HOME/.kube/config

Run 'kubectl get nodes' to see this node join the cluster
```

同样根据提示，创建文件夹，拷贝文件

```bash
$ mkdir -p $HOME/.kube
$ sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
$ sudo chown $(id -u):$(id -g) $HOME/.kube/config
```



## 七、安装pod网络calico（一个master）

**注意：只需要在其中一个master节点上执行**

### 7.0、删除k8s的污点设置

```bash
# 查看污点设置
$ kubectl get no -o yaml | grep taint -A 5

#删除污点设置（根据key删除）
kubectl taint nodes --all node.kubernetes.io/not-ready-
```



### 7.1、下载资源清单文件

在线下载配置文件地址是： https://docs.projectcalico.org/manifests/calico.yaml

```bash
$ wget https://docs.projectcalico.org/manifests/calico.yaml
```

### 7.2、修改资源清单文件

查找 DaemonSet
 找到下面的容器**containers**部分

![img](https://img2023.cnblogs.com/blog/2908207/202212/2908207-20221209004100615-1925036642.png)

如果有多个网卡，需要添加网卡

```yaml
- name: CLUSTER_TYPE
  value: "k8s,bgp"
# Auto-detect the BGP IP address.
- name: IP
  value: "autodetect"
# Enable IPIP
- name: CALICO_IPV4POOL_IPIP
  value: "Always"
#在这里指定网卡 添加下面两行
- name: IP_AUTODETECTION_METHOD
  value: "interface=ens33"
# Enable or Disable VXLAN on the default IP pool.
- name: CALICO_IPV4POOL_VXLAN
  value: "Never"
```

修改CIDR，将CIDR修改成上面初始化时pod的内部网段

对应项：

- `--pod-network-cidr=10.244.0.0/16`
- `podSubnet: 10.244.0.0/16`

```yaml
# The default IPv4 pool to create on startup if none exists. Pod IPs will be
# chosen from this range. Changing this value after installation will have
# no effect. This should fall within `--cluster-cidr`.
#
#这部分原本是注释的，需要去掉#号，将192.168.0.0/16修改成10.244.0.0/16
- name: CALICO_IPV4POOL_CIDR
  value: "10.244.0.0/16"
# Disable file logging so `kubectl logs` works.
- name: CALICO_DISABLE_FILE_LOGGING
  value: "true"
```

### 7.3、安装calico

```bash
#提前下载镜像（calico.yaml中需要的镜像） 
calico/cni:v3.25.0 
calico/node:v3.25.0 
calico/kube-controllers:v3.25.0
```

### 7.4、查看各节点

```bash
$ kubectl get nodes
NAME     STATUS   ROLES           AGE   VERSION
master   Ready    control-plane   21m   v1.25.4
node     Ready    <none>          20m   v1.25.4


status 显示为 ready
```

### 7.5、测试集群网络是否正常

```bash
$ kubectl run busybox --image busybox:1.28 --restart=Never --rm -it busybox -- sh
/ # nslookup kubernetes.default.svc.cluster.local
Server:    10.96.0.10
Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local

Name:      kubernetes.default.svc.cluster.local
Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local
```

10.96.0.10 就是我们coreDNS的clusterIP，说明coreDNS配置好了。
 解析内部Service的名称，是通过coreDNS去解析的。

注意：
 **busybox要用指定的1.28版本，不能用最新版本，最新版本，nslookup会解析不到dns和ip**