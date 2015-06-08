Record
---------------------------------------------------------------

[start(i_vid, i_callback)](#newstreami_vid-i_callback) -- 開始錄影

[stop(i_vid, i_callback)](#delstreami_vid-i_callback) -- 結束錄影	

[listRecord()](#listrecord)  -- 取得錄影檔案列表

[getRecordById(i_vid)](#getrecordbyidi_vid) -- 取得特定錄影檔案資料



***---------------------------------------------------------------***

###start(i_vid, i_callback);

功能說明：新增串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 串流網址

 + 傳出(output)

  變數名稱: callback( error, o_info )

  變數類型: 

  變數說明: error = null(沒錯誤)，error != null(發生錯誤)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Record.start(tempVid ,function ( error , o_info ){
	});	
---

***---------------------------------------------------------------***

###stop(i_vid, i_callback);

功能說明：刪除串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影片ID

 + 傳出(output)

  變數名稱: callback( error , o_info )

  變數類型: 

  變數說明: error = null(沒錯誤)，error != null(發生錯誤)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Record.stop(tempVid ,function ( error , o_info  ){
	});	
---

***---------------------------------------------------------------***

###listRecord();

功能說明：取得串流列表

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: 未定義

  變數類型: Array[Object]

  變數說明: 串流資料的陣列

 + 回傳(return)

  無

 + 範例:
---
	var l_recordAr = IC.Video.Record.listRecord();	
---

***---------------------------------------------------------------***

###getRecordById(i_vid);

功能說明：取得指定串流資料

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

 + 傳出(output)

  變數名稱: 未定義

  變數類型: Object

  變數說明: 串流資料

 + 回傳(return)

  無

 + 範例:
---
	var l_objRecord = IC.Video.Record.getRecordById(l_vid);	
---

***---------------------------------------------------------------***
