
###IC.Utility.HTTPpost(url_request, data_obj, onDone, content_type, encoding);

onDone = function(error, res, resObj)


[參考資料](http://stackoverflow.com/questions/6158933/http-post-request-in-node-js)


功能說明
------------

獲得  ByteString  ，可設定獲得文字長度。


HTTPpost = function (url_request, data_obj, onDone, content_type, encoding) {


}


變數說明
---------------
+ 傳入(input)
###IC.Utility.HTTPpost(url_request, data_obj, onDone, content_type, encoding);

        + url_request; 

        變數類型:  String

        變數說明: 傳送位置的URL

        + data_obj; 

        變數類型:  Object Data 

        變數說明: {"NAME" : NAME  }

        + content_type; 

        變數類型:  String

        變數說明: 網頁Content設定，無指定，預設 application/json 。 

            + content_type = form; 

        + encoding; 

        變數類型:  String

        變數說明: 網頁編碼設定，無指定，預設 UTF8 。


+ 傳出(callback)

        + onDone(error, res, resObj)

        變數類型:  callback function 

        變數說明: onDone = function(error, res, resObj)

            + error 

           變數類型:  string

           變數說明: 網頁傳送錯誤訊息

            + res

           變數類型:  JSON Object 

           變數說明: 網頁，連線資訊

            + resObj

           變數類型:  JSON Object  

           變數說明: 網頁畫面，資料。


+ 回傳(return)
    
    無