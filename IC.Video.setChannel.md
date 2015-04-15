
### IC.Video.setChannel({});


功能說明
------------

新增/或設定一個新的 video channel


變數說明
---------------
+ 傳入(input)
    
    + {id: , in: , }

      變數類型:  Object

      變數說明: id: channel id, in: [] 輸入來源, onDone: 

+ 傳出(callback)

    + onDone: function ({id, message})
		
        變數類型:  id: String, message: String

        變數說明: 如果設定成功，則回傳 channel id ，其成功訊息；若不成功，則回傳錯誤，及錯誤訊息。


+ 回傳(return)
    	
	 + return id; 

        變數類型:  String

        變數說明: channel id 。
