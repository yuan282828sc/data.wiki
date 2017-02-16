1. tar -zxvf ./httpd-2.2.32.tar.gz 
注意：如果解压失败，请确认在windows上用WinRAR能否解压，来确定下载的文件是否能用（经常下载中断导致文件根本不能用）
2. cd ./httpd-2.2.32/
3. ./configure --prefix=/usr/dyy/apache/server/
预编译，置顶安装目录位置
4. make
5. make install
6. ./apachectl start
如果启动失败，去conf文件夹下，更改配置文件：httpd.conf 为：去掉注释 ServerName 10.179.175.77:80

到你的安装目录下的bin文件夹中，来启动Apache，注意根文件夹路径为：htdocs