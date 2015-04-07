
###IC.Utility.emailText(msg, onSuccess, onFail) ;

onSuccess= function( res )

onFail= function( message )


設定 EMAIL 資訊， 需要設定 IC.Settings.EMAIL_CONFIG 。

功能說明
------------

發送EMAIL 功能。


emailText = function (msg, onSuccess, onFail) {


}


變數說明
---------------
+ 傳入(input)
    
    + msg

      變數類型:  String

      變數說明: E-MAIL 信件內容。


+ 傳出(callback)

   + onSuccess(res)

      變數類型:  callback function 

      變數說明: 成功回傳。 onSuccess= function(res) 

         + res

            變數類型:  Boolean

            變數說明: 傳出，true。


   + onFail(message)

      變數類型:  callback function 

      變數說明: 失敗回傳。 onFail = function(message)

         + message

            變數類型:  String  

            變數說明: 傳出，錯誤訊息。


+ 回傳(return)
    
    無