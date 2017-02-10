1，#db.getCollection('user').find({},{Function:1})  //查询指定字段
2，List<DBObject> list = DBCollection.find(null, new BasicDBObject("Name", true)).skip(skip_count).limit(limit_count).toArray(); //分页查询
3，DBCollection.distinct("Name"); //去重指定字段