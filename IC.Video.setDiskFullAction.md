
[goto return] (https://github.com/imonology/ImonCloud-Doc/wiki/IC.Video.setDiskFullAction "return") 
### IC.Video.setDiskFullAction()


功能說明
------------

設定磁碟存檔滿時，IC.Video 所對應的動作。

變數說明
---------------
+ 傳入(input)
    
    + {action: }

      變數類型:  Object

      變數說明: action: 若為 "deleteOld" 表示磁碟滿時，讓 IC.Video 刪除舊存檔; 若為 "stopAll" 表示讓 IC.Video 停止所有錄影。

+ 傳出(callback)

    無

return
------

+ <tag  attribute1="return"> 回傳(return) </tag> 
    	
	 + return true | false

        變數類型:  Boolean

        變數說明: 設定動作成功則回傳 true, 不成功則回傳 false 。
