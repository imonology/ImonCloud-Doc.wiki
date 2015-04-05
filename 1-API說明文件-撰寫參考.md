###API 樣板

 IC.xxx.Name(i_Data1,i_Data2,o_func);

功能說明
--------------------------------

 一些簡單說明這個FUNCTION 在做的事情

Name(i_Data1,i_Data2,o_func){

+ return 0 ;
+ reutrn obj ;

}

變數說明
--------------------------------
+ i_Data1 = Object

變數說明：傳入 連線資料 物件

+ i_Data2 = Int

變數說明：傳入 人物資料 物件

+ o_func = callback

說明：傳出 回傳CALLBACK(callback_data)

變數說明：callback_data   資料 物件

回傳值 說明
--------------------------------

說明：回傳 return  0  , return obj 

回傳變數說明：data 資料物件

使用範例
--------------------------------

範例 IC.xxx.xxx( "abc",123 , function (data) ) ;




