
###IC.Utility.getLocalPort (onDone, name);

onDone = function(res)


功能說明
------------

 -- 獲得 Local Port


getLocalPort = function (onDone, name) {

	var url = 'http://' + IC.Settings.IP_MONITOR + ':' + IC.Settings.PORT_MONITOR + '/getPort/' +  name ;

}


變數說明
---------------
+ 傳入(input)
    
    + name

      變數類型:  String

      變數說明: PORT NAME 


+ 傳出(callback)

   + onDone(resj)

      變數類型:  callback function 

      變數說明: onDone = function(res)

         + res

            變數類型:  JSON Object 

            變數說明: 回傳 0 。 OR 。 PORT



+ 回傳(return)
    
    無