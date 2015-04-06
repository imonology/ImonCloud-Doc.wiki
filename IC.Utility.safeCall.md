
###IC.Utility.safeCall(callback) ;

功能說明
------------

獲得  ByteString  ，可設定獲得文字長度。


safeCall = function (callback) {

	var return_value = undefined;

	if (typeof callback !== 'function')

        return return_value;

}


變數說明
---------------
+ 傳入(input)

    無

+ 傳出(callback)

    無

+ 回傳(return)

    + return return_value; 

        變數類型:  boolean

        變數說明: 假如 callback 不是function, 回傳 false ;