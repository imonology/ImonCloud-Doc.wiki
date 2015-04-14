
## IC.Standalone.diskSpace({onDone: });

功能說明
------------

此功能會回傳磁碟空間、已使用空間、剩餘空間。
This function gets information about disk spaces, used spaces, and free spaces.


變數說明
---------------
+ 傳入(input)
    
    + onDone

      變數類型:  Function

      變數說明: 用來接收回傳的資料 

+ 傳出(callback)
	
onDone: function (result) {}
Just put a callback function named onDone to receive returned results.
{err: , disk: }

The returned result will be an object with two items, err and disk.

If (err === null) indicates that no error occurs, otherwise err returns error messages.
Your can use disk information if no error occurs.

+ 回傳(return)
    
	 + 無
	
