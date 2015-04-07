
###IC.Utility.safeCall(callback) ;

一般 callback 方式

var result = onDone(para1, para2, para3..)


防呆 callback 方式

var result = IC.Utility.safeCall(onDone, para1, para2, para3...)


/dev/settings.js

if (settings.MODE === 'dev' || settings.MODE === 'src') {

    settings.SAFE_CALL        = false;

}
else if (settings.MODE === 'prod') {

    settings.SAFE_CALL        = true;

}


settings.SAFE_CALL  設定 是否安全執行 callback



功能說明
------------

執行 callback 的安全執行方式。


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