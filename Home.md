Welcome to the docker-XtraBackup-MySQL-Master-Slave wiki!
### docker pull Ubuntu 镜像
`docker pull ubuntu` 默认是Ubuntu最新版本
`docker pull ubuntu:14.04` 选择Ubuntu的14.04版本镜像
### 用Ubuntu镜像起两个容器充当主从服务器
 **起mysql-master1的主服务器**
`docker run --name mysql-master1 -it ubuntu bash` 
 **起mysql-slave1的主服务器**
`docker run --name mysql-slave1 -it ubuntu bash`