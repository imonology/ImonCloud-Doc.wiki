
###IC.Utility.timeoutCall(callback, timeout, msg) ;

功能說明
------------

獲得  ByteString  ，可設定獲得文字長度。


timeoutCall = function (callback, timeout, msg) {

        return function () {};

}


變數說明
---------------
+ 傳入(input)

    + callback; 

        變數類型:  function

        變數說明: callback function 

    + timeout; 

        變數類型:  int 

        變數說明: timeout 秒數( 1/1000 )


    + msg; 

        變數類型:  String

        變數說明:  timeOut Callback 加入 LOG.error(msg); 

+ 傳出(callback)

    無

+ 回傳(return)

    + return function () {}; 

        變數類型: function

        變數說明: 假如，callback 不等於 function ，或者  timeout 不等於 number ，回傳空 function