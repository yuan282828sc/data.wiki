# 下载地址：  http://memcached.org/latest  
 memcached-1.4.34.tar.tar

 tar -zxvf ./memcached-1.4.34.tar.tar 

cd ./memcached-1.4.34/

 ./configure --prefix=/usr/local/memcached

 make

make install

 /usr/local/memcached/bin/memcached -d -m  64m -u root -l 10.179.175.77 -p 11211 -c 256   



javaTest:
http://www.runoob.com/try/download/spymemcached-2.10.3.jar

@Test
	public void testConnect(){
		 try{
	         // 连接本地的 Memcached 服务
	         MemcachedClient mcc = new MemcachedClient(new InetSocketAddress("10.179.175.77", 11211));
	         System.out.println("Connection to server sucessful.");
	      
	         // 存储数据
	         Future fo = mcc.set("run333333333oob", 900, "Free33333333333Education");
	      
	         // 查看存储状态
	         System.out.println("set status:" + fo.get());
	         
	         // 输出值
	         System.out.println("runoob value in cache - " + mcc.get("run333333333oob"));

	         // 关闭连接
	         mcc.shutdown();
	         
	      }catch(Exception ex){
	         System.out.println( ex.getMessage() );
	      }

	}



