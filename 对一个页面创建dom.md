if(msg instanceof Array ){
		    		 for(msg_item in msg){
		    			 var psth_item = msg[msg_item] ; 
		    			 var sub = document.getElementById("path_element_id") ; 
		    			 
		    			 var div_father = document.createElement("div") ; 
		    			 div_father.className = "form-group" ;
		    			 var oa=document.createAttribute("name");
		    			 div_father.attributes.setNamedItem(oa);
		    			 div_father.setAttribute("name","createDiv");
		    			 
		    			 
		    		 
		    			 
		    			 var div_label = document.createElement("label") ; 
		    			 div_label.className = "col-md-3 control-label" ; 
		    			 
		    			 div_father.appendChild(div_label) ; 
		    			 
		    			 
		    			 var div_child01 = document.createElement("div") ; 
		    			 div_child01.className   = "col-md-3" ; 
		    			 div_child01.innerText = psth_item ; 
		    			 
		    			 div_father.appendChild(div_child01) ; 
		    			  
		    			 var div_child02 = document.createElement("div") ; 
		    			 div_child02.className   = "col-md-1" ; 
		    			 
		    			 
		    			 var zh_sub = psth_item.substring(psth_item.lastIndexOf(".")+1) ; 
		    			// alert(zh_sub) ; 
		    			 
		    			 if(zh_sub=="bak"){
		    				 var a_href = document.createElement("a") ; 
			    			 a_href.innerText = "恢复" ; 
			    			 a_href.href="javascript:void(0);" ; 
			    			 div_child02.appendChild(a_href) ;
			    			 a_href.onclick = function(){
			    				 var current_path = $(this).parent("div").parent("div").parent("div").find("input[name='linux_path']") ;
			    				 var bak_path = $(this).parent("div").parent("div").children("div[class='col-md-3']") ; 
			    				 var end_path=current_path.val()+"/"+bak_path.html() ; 
			    				// alert(end_path) ; 
			    				 $.ajax({
			    					 method:"post" ,
			    					 data:{
			    						 "ip_address":$("input[ name='ip_address']").val(),
			    						 "account":$("input[name='account']").val(),
			    						 "password":$("input[name='password']").val(),
			    						 "file_path":end_path,
			    					      } , 
			    					 url:$("#base_url").val()+"/add/recoverSoFile" ,
			    					 success:function(msg){
			    						 alert(msg) ; 
			    					 } , 
			    					 error :function(msg){
			    						 alert(msg) ; 
			    					 }
			    				 
			    					 
			    				 }) ; 
			    			 }
		    			 }else{
		    				 var a_href = document.createElement("a") ; 
			    			 a_href.innerText = "替换" ; 
			    			 a_href.href="javascript:void(0);" ; 
			    			 div_child02.appendChild(a_href) ; 
			    			 a_href.onclick = function(){
			    				 
			    				 var linux_node = $(this).parent("div").parent("div").parent("div").find("input[name='linux_path']") ; 
			    				 
			    				 var so_name = $(this).parent("div").parent("div").children("div[class='col-md-3']") ; 
			    				 
			    				 var path=linux_node.val()+"/"+so_name.html() ; 
			    				 
			    				 linux_node.val(path);
			    				 
			    			 } ; 
			    			
			    			  
		    			 }
		    			 
		    		