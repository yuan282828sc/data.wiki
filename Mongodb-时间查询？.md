db.getCollection('user').find({ "Function.CloudEPC开发人员一键式安装" : { "$exists" : true} , "BeginTime" : { "$lte" : "2015-12-01 23:59:59"}})






db.getCollection('user').remove({ "Function.CloudEPC开发人员一键式安装" : { "$exists" : true} , "BeginTime" : { "$lte" : "2016-6-22 23:59:59"}}) 



