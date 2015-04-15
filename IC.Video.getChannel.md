
### IC.Video.getChannel({id: , onDone: });


功能說明
------------

取得 video channel 的資料。

變數說明
---------------
+ 傳入(input)
    
    + {id: , onDone: } 

      變數類型:  Object

      變數說明: 若有填入 id, 則只回傳該特定 video channel 資料，若無，則回傳所有 video channel 資料。

+ 傳出(callback)

    + onDone: function ({})

      變數類型:  Object

      變數說明: 回傳 video channel 資料。

+ 回傳(return)
    	
	 + return false; 

        變數類型:  Boolean

        變數說明: 若執行過程有誤，則回傳 false  。
