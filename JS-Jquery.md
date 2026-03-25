`POST запрос ajax`  
  
    AjaxPost(data) {
	    console.log(data);
	    $.ajax({
		    method: 'POST',
		    url: 'ajax.php',
		    dataType: 'json',
		    data: data,
		    success: function(res) {
			    console.log(res);
		    },
	    })
    }