
###IC.Utility.readFile(path, onDone);

onDone = function( res )


功能說明
------------

開檔案


readFile = function (path, onDone) {

	IC.fs.readFile(path, 'utf-8', function (err, data) { onData(data) }

}


變數說明
---------------
+ 傳入(input)
    
    + path

      變數類型:  String

      變數說明: 檔案位置 的 PATH 


+ 傳出(callback)

   + onDone( res )

      變數類型:  callback function 

      變數說明: onDone = function( res)

         + res

            變數類型:  String 

            變數說明: 檔案資料， 如無資料為 NULL  。

+ 回傳(return)
    
    無	