# 链接出处：http://www.cnblogs.com/hoojo/archive/2011/06/01/2066426.html
5、从指定主机上克隆数据库
db.cloneDatabase(“127.0.0.1”);
将指定机器上的数据库的数据克隆到当前数据库
 
6、从指定的机器上复制指定数据库数据到某个数据库
db.copyDatabase("mydb", "temp", "127.0.0.1");
将本机的mydb的数据复制到temp数据库中


最终检验版：> db.copyDatabase("dummy","dummy","10.179.175.245");

