centos6.6自带的yum源中没有ansible安装包，需要先安装epel yum源
yum install epel-release

yum安装
yum install epel-release

查看安装的rpm包
rpm -qa | grep ansible
ansible-2.6.13-1.el6.noarch

设置免密码认证登录
生成公匙
# ssh-keygen
从管理主机复制到被管理节点机器
# ssh-copy-id -i /root/.ssh/id_rsa.pub  root@192.168.30.201
测试
ssh root@192.168.30.201