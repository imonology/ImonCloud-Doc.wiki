
###IC.Utility.mkdirParent(dirPath, mode, callback);

callback = function(error)



功能說明
------------

建立 mkdir , fs.mkdir(dirPath, mode, callback )


mkdirParent = function (dirPath, mode, callback) {

			callback && callback(error);

}


變數說明
---------------
+ 傳入(input)
    
    + dirPath, , 

      變數類型:  String

      變數說明: 檔案位置的 PATH

    + mode

      變數類型: String

      變數說明: FILE MODE


+ 傳出(callback)

   + callback(error)

      變數類型:  callback function 

      變數說明: callback = function(error)

         + error 

            變數類型:  string

            變數說明: 網頁傳送錯誤訊息

       

+ 回傳(return)
    	
    無