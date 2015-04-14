
### patchCallback({id: , action: , callback: });


功能說明
------------

每一項工作排程項目都會被記錄到資料庫，以便在重新啟動專案伺服器之後，還能保有在關閉專案伺服器之前的排程工作設定。由於 callback functions 無法隨著排程工作一起被儲存到資料庫中，因此必要在伺服器啟動時，將有可能用到的 callback functions 補回 IC.Schedule 當中。





變數說明
---------------
+ 傳入(input)
    
    + {id: , action: , callback: }

      變數類型:  Object

      變數說明: 資料

+ 傳出(callback)
	
    無

+ 回傳(return)
    
	無



