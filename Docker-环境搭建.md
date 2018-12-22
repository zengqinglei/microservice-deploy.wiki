# 微服务系列之docker环境搭建

[上篇文章](environment-config)给大家提供搭建两种操作系统环境，这篇同样docker搭建环境也提供两种服务器环境搭建教程，docker环境搭建完毕后，接下来都是基于docker部署，基本无需再区分环境。

## ubuntu 16.04/18.04 lts 安装docker-ce

``` bash
# 切换至root账户，并安装docker
sudo bash
# 更新程序包索引,并添加使用https传输软件包、ca证书
apt-get update
apt-get install apt-transport-https ca-certificates
# 添加docker 官方软件源的GPG密钥
apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
# 添加docker软件源
echo "deb https://apt.dockerproject.org/repo ubuntu-xenial main" | sudo tee /etc/apt/sources.list.d/docker.list
apt-get update
# 以上准备就绪后就可以安装最新版docker-engine了
apt-get install docker-engine
# 启动docker，并设置开启启动
systemctl start docker
systemctl enable docker
# 配置docker镜像加速(大家也可以自行找加速提供方)，docker 中国官方镜像库只包含流行的公有镜像，私有镜像仍需要从美国镜像库中拉取。
vim /etc/docker/daemon.json
# 添加如下代码
```
``` json
{
    "registry-mirrors": ["https://registry.docker-cn.com"],
    "live-restore": false
}
```
``` bash
# 如不用 docker 中国官方镜像，可以用阿里云 docker 镜像加速器，打开网址：阿里云镜像管理
```
![docker-1](https://user-images.githubusercontent.com/7374317/49779925-61cb0300-fd47-11e8-8a66-240fcad46714.png)
``` bash
# 重新加载配置并且重新启动
systemctl daemon-reload
systemctl restart docker
# 检查加速器是否生效，输入命令后出现下图说明生效
docker info | grep "Registry Mirrors" -A 1
```
![docker-2](https://user-images.githubusercontent.com/7374317/49779943-73aca600-fd47-11e8-9d7e-b05e1c867901.png)

## centos 7 安装docker-ce

``` bash
# 卸载旧版docker
yum install -y yum-utils device-mapper-persistent-data lvm2
# 下面提供两种方式，推荐方式一
```
``` bash
# 方式一：使用命令yum安装
# 安装依赖包
yum install -y yum-utils device-mapper-persistent-data lvm2
# 设置存储库
yum-config-manager --add-repo https://mirrors.ustc.edu.cn/docker-ce/linux/centos/docker-ce.repo
# 更新软件源并安装docker-ce
yum makecache fast
yum install -y docker-ce
```
``` bash
# 方式二：使用一键脚本安装
curl -fsSL get.docker.com -o get-docker.sh
sudo sh get-docker.sh --mirror Aliyun
```
``` bash
# 启动，并设置开机启动
systemctl start docker
systemctl enable docker
# 配置中国dokcer镜像，请参照上面的ubuntu配置镜像加速
```

## 安装 docker-compose (centos，ubuntu 通用)

``` bash
# 从网址：https://github.com/docker/compose/releases 下载最新版本 (下载有点慢，最好FQ)
curl -L https://github.com/docker/compose/releases/download/1.22.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
# 查看版本( centos 7 root 账户执行下面命令提示命令找不到，需多执行一条命令: ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose)
docker-compose -v
```

## 测试docker示例，Hello World

``` bash
# 拉取hello world镜像
docker pull library/hello-world
# 查看镜像
docker images
# 运行hello world镜像
docker run hellow-world
# 输入如下结果后，hellow world就会停止运行，有些容器不会自动终止，因为提供的是服务，比如Mysql镜像等。
```
![docker-3](https://user-images.githubusercontent.com/7374317/49779946-75766980-fd47-11e8-8550-8ad0f81e2f83.png)

**到这里，我们本次各服务器的docker环境就搭建完成了。**

## docker常备命令以及相关资料

### docker 常用命令

``` bash
# 查看 docker 版本
docker --version
# 查找镜像
docker search image_name
# 拉取docker镜像
docker pull image_name
# 查看宿主机上的镜像，Docker镜像保存在/var/lib/docker目录下:
docker images
#  删除镜像
docker rmi docker.io/tomcat:7.0.77-jre7 或者 docker rmi b39c68b7af30
# 查看当前有哪些容器正在运行
docker ps
# 查看所有容
docker ps -a
# 启动、停止、重启容器命令：
docker start container_name/container_id
docker stop container_name/container_id
docker restart container_name/container_id
# 跟随 docker 启动
docker start container_name/container_id --restart=always
# 后台启动一个容器后，如果想进入到这个容器，可以使用attach命令：
docker attach container_name/container_id
# 删除容器的命令：
docker rm container_name/container_id
# 删除所有 container
docker rm $(docker ps -a -q)
# 删除所有 image
docker rmi $(docker images -a -q) --force
# 查看 docker 日志
docker logs
# 查看当前系统Docker信息
docker info
# 显示容器总文件大小
docker ps -s
# 构建镜像
docker build
# 进入容器并执行 bash 命令（Ctrl + D 退出）
docker exec -it container_name bash
# 查看docker资源使用情况
docker stats
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
# 删除无标签的镜像
docker rmi $(docker images -f "dangling=true" -q)
# 根据正则表达式删除镜像
docker rmi $(docker images | grep "<none>"| awk "{print $3}") --force
# docker编排后台运行
docker-compose up -d
# docker编排编译运行
docker-compose up --build
# docker编排指定编排文件运行
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

### 推荐资料

* docker ui 管理：https://www.cnblogs.com/sparkdev/p/9238796.html
* 搭建 docker 私有仓库：http://www.cnblogs.com/calvinK/p/7060066.html