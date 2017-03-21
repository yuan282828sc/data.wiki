
	$("#submit_button_id").click(function(){
		  var formData = new FormData($( "form:first" )[0]);  
	      $.ajax({  
	          url  : $("#base_url").val()+"/add/addHandle" ,  
	          type : 'POST',  
	          data : formData,  
	          async: false,  
	          cache: false,  
	          contentType: false,  
	          processData: false,   
	          success    : function (returndata) { 
	        	  	alert("success:"+returndata) ; 
	          },  
	          error     : function (returndata) {  
	              alert("error:"+returndata);  
	          }  
	     });
	}) ; 
	
	
	