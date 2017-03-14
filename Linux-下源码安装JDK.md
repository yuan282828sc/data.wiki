Linux 下源码安装JDK
一,找到.tar.gz源码包

将jdk1.XXXXXXX.tar.gz源码包放在你想方的位置，比如我就放到u盘的

1,   mkdir /mnt/udisk                                              #创建挂载点：

2,   mount  /dev/sdb1  /mnt/udisk                            #将u盘挂载到/mnt/udisk

3,   tar zxvf /mnt/udisk/xxxx/jdk1.XXXXXXX.tar.gz    /usr/local/java           #将压缩文件解压到 /usr/local/java 下

4,   mv  /usr/local/java/jdk1.7xxxxxx  /usr/local/java/jdk1.7                       #将解压后的文件的名字改短一点，方便后面设置环境变量（当然这一步也可以不改文件名字）

二,设置环境变量

1,   vim /etc/profile                          #设置配置文件

export JAVA_HOME=/usr/local/java/jdk1.7

export CLASSPATH=.:%JAVA_HOME%/lib/dt.jar:%JAVA_HOME%/lib/tools.jar

export PATH=$PATH:$JAVA_HOME/bin

 

2,    source /etc/profile                     #申明环境变量