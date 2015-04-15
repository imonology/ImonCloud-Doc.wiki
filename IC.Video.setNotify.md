
### IC.Video.setNotify()


功能說明
------------

設定當 IC.Video 發生事件時，要觸發的 callback function.

變數說明
---------------
+ 傳入(input)
    
    + {onNotify: }

      變數類型:  Object

      變數說明: onNotify 是一個 callback function, 當 IC.Video 發現錯誤事件時(例如磁碟快滿、串流錯誤)，會觸發。

+ 傳出(callback)

    無

+ 回傳(return)
    	
	 + return true | false ; 

        變數類型:  Boolean

        變數說明: 若設定成功則傳回 true; 失敗則傳回 false 。
