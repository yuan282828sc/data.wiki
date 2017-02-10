 Pattern pattern = Pattern.compile(w3Account + "$", Pattern.MULTILINE);
		 BasicDBObject BasicDBObject =    new BasicDBObject("$regex", pattern);
		 DBObject query = new BasicDBObject();
		 query.put("Name", BasicDBObject);
	     
		DBCursor cur = DBCollection.find(query);
        ArrayList list1  = new ArrayList<>() ; 
       
        
        
        while (cur.hasNext()) {
        	DBObject  DBObject = cur.next() ; 
        	list1.add(DBObject) ; 
        	System.out.println(DBObject);
        	
        }