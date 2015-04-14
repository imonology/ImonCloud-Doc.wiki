

## whichPartition({path: , onDone: });

功能說明
------------

輸入路徑，並回傳此路徑屬於何分割區。
When give an existing path, this function returns corresponding partition by onDone callback function.



變數說明
---------------
+ 傳入(input)
    
    + {path: , onDone: }

      變數類型:  Object

      變數說明: 資料

+ 傳出(callback)
	
	+ (err, {resolvedPath: , mount: , drive: })
    onDone: err: 若執行過程有任何錯誤，回傳 false。
	resolvedPath: 經過處理的路徑
	mount: 若系統是 *x 則回傳掛載點 mount point, 例如 / 
	drive: 若系統是 Windows 則回傳磁碟代號，例如 A: ~ Z:

+ 回傳(return)
    
	 + return Boolean; 

        變數類型:  Boolean

        變數說明: 若執行過程有任何錯誤，回傳 false。
	


### Input

path: The path is a string. If given path exists, onDone callback function will return corresponding partition. If given path does not exist, return an error message.

onDone: callback function

### output

err, {resolvedPath: , mount: }



{err: , resolvedPath: , mount: }







