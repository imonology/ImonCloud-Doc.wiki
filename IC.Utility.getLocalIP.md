
###IC.Utility.getLocalIP(onDone) ;

功能說明
------------

 使用 Callback 傳出 localIP 。

getLocalIP = function (onDone) {

        return IC.Utility.safeCall(onDone, localIP);

}


變數說明
---------------
+ 傳入(input)

    無

+ 傳出(callback)

    無

+ 回傳(return)

    + return IC.Utility.safeCall(onDone, localIP); 

        變數類型:  callback function

        變數說明: 使用 Callback 傳出 localIP 。