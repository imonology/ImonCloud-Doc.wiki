
### IC.Standalone.isEnoughDiskSpace();


功能說明
------------

查詢某個 partition 或 drive 空間是否足夠。



變數說明
---------------
+ 傳入(input)
    
    + {path: , K: , onDone: }

      變數類型:  Object

		path: 要偵測的路徑
		b: 指定 bytes 數量
		K: 指定 KB
		M: 指定 MB
		G: 指定 GB

      變數說明: 資料

+ 傳出(callback)
	
     + (err, result, remaining)

        變數類型:  有三項

        變數說明: err: 回傳是執行過程否有出現問題。 result: 空間是否足夠。 remaining: 扣掉指定的空間後，還剩餘空間。
			

+ 回傳(return)
    
	 + return Boolean; 

        變數類型:  Boolean

        變數說明: 回傳是執行過程否有出現問題。
	


