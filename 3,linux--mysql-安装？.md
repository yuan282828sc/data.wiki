1.mkdir -p /usr/local/mysql/bin  
2.ln -s /home/mysql/product/5.6/mysql-1/bin/mysqld /usr/local/mysql/bin/mysqld 




安装包：mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz

使用xshell连接linux服务器使用root用户名登录依执行命令：

======================================================

/usr/sbin/groupadd mysql 　　【添加mysql组】

/usr/sbin/useradd -d /var/lib/mysql -s /sbin/nologin -g mysql mysql

mkdir -p /usr/local/src/mysql 【新建mysql文件夹】

cd / 　　【打传安装包目录】

mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz 【传安装包服务器根目录】

mv  mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz  /usr/local/src/mysql【根目录安装包移文件夹】

cd  /usr/local/src/mysql　　【打目录】

tar -zxvf mysql-5.6.30-linux-glibc2.5-x86_64.tar.gz　　【解压安装包】

cp mysql-5.6.30-linux-glibc2.5-x86_64 /usr/local/mysql -r　　【复制文件】

cd /usr/local　　【打目录】

chown -R mysql:mysql mysql/

cd /usr/local/mysql/scripts/　　【打目录】

./mysql_install_db --user=mysql --basedir=/usr/local/mysql --datadir=/usr/local/mysql/data【执行脚本】

cd /usr/local/mysql/support-files　　【打目录】

cp my-default.cnf /etc/my.cnf【复制文件新路径及文件名】

　　　　cp: overwrite `/etc/my.cnf'?Y【Y】

cp mysql.server /etc/init.d/mysql【复制文件新路径】

vim /etc/profile【编辑软件运行环境】
vim i（编辑些内容） esc（进入normal） w（保存文件） q（保存退文件）
###############################################################
export MYSQL_HOME=/usr/local/mysql
export PATH=$MYSQL_HOME/bin:$PATH 
###############################################################
source /etc/profile

chkconfig --add mysql

chkconfig mysql on

service mysql start
/usr/local/mysql/bin/mysqladmin -u root password 'rootroot'【修改数据库root密码】

grant all privileges on tdcdb.* to 'root'@'%' identified by 'rootroot' 【给mysql用户配权限】
flush privileges;

vim /etc/sysconfig/iptables【编辑访问端口号】
###############################################################
-A INPUT -m state --state NEW -m tcp -p tcp --dport 3306 -j ACCEPT（添加3306端口号）
###############################################################
service iptables restart
netstat -ntlp

mysql -u root -p （命令未找使用： ln -s /usr/local/mysql/bin/mysql /usr/bin）
create user 'tdc'@'%' identified by 'P@ssw0rd';【创建数据库访问用户】
create database if not exists `tdcdb`;【创建数据库】

grant all privileges on tdcdb.* to 'tdc'@'%' identified by 'P@ssw0rd';【给tdc用户配访问密码】
flush privileges;

vi /etc/my.cnf【编辑配置文件支持语言设置】
###############################
[client]
default-character-set=utf8

[mysqld]
character-set-server=utf8

[mysql]
default-character-set=utf8
###############################
service mysql stop【重新启mysql服务】
service mysql start

======================================================

linux 用命令：

pwd：查看前路径

ll：2写L查看前目录所文件

cd：打目录包括路径址及文件夹

vi 文件名：编辑linux文件使用写【I】命令进行编辑编辑完点击【ESC】按钮跳编辑输入【:wq】命令退保存；

注意：linux文件能打直接修改能通vi命令进行修改

======================================================

卸载程序式：

ps -ef | grep mysql
/etc/init.d/mysql status
whereis mysql
find / -name mysql【找所文件名mysql文件列表】
rm -rf /usr/local/mysql/【使用rm命令移除列表文件】
rm -rf /etc/my.cnf【使用rm命令移除列表文件】