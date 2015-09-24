Stream
---------------------------------------------------------------

[new( i_obj, cb )](#newi_obji_callback) -- 新增影音串流來源(目前前端不使用)

[del( streamID, cb )](#deli_vid-i_callback) -- 刪除影音串流來源(目前前端不使用)

[enable( streamID, cb )]	-- 啟用影音串流(目前前端不使用)
[disable( streamID, cb )]	-- 停用影音串流(目前前端不使用)

[start( streamID, player, cb )](#starti_vid-i_objvideo-i_callback ) -- 播放串流

[stop( streamID, cb )](#clear) -- 釋放 WEBRTC 資源 

[getList()](#getlist)  -- 取得串流列表(未傳值:撈全部, 傳i_vid:指定資料)




***---------------------------------------------------------------***

###new(i_obj, i_callback);

功能說明：新增串流

變數說明：

 + 傳入(input)

  變數名稱: i_obj

  變數類型: object

  變數說明: { type  ,  url  }

  type =   DVR   ,IPCAM 

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.new( document.getElementById('address').value,
	procees_REST );
---
***---------------------------------------------------------------***

###del(i_vid, i_callback);

功能說明：刪除串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影片ID

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.del( document.getElementById('vid').value,
	procees_REST );
---

***---------------------------------------------------------------***

###start(i_vid, i_objVideo, i_callback);

功能說明：播放串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

  變數名稱: i_objVideo

  變數類型: 網頁上須先有空的VIDEO物件

  變數說明: 

 + 傳出(output)

  變數名稱: callback( type, res ) (沒有用的)

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.start( document.getElementById('vid').value,
 	document.getElementById('video'), procees_REST );
---

***---------------------------------------------------------------***

###stop(i_vid, i_callback);

功能說明：釋放 WEBRTC 資源 

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

 + 傳出(output)

  變數說明: callback(err); (沒有用的)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.stop();
---

***---------------------------------------------------------------***

###getList();

功能說明：取得串流列表

變數說明：

 + 傳入(input)

  (未傳值:撈全部, 傳i_vid:指定資料)

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 陣列

  變數說明: type : (封包名稱)，res : (串流資料陣列)

  res : Object : { 'id':影像ID, 'url':串流網址}

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.getList( procees_REST );
---

***---------------------------------------------------------------***

###getById(i_vid);

功能說明：取得指定串流資料

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.Stream.getById( document.getElementById('vid').value,
	procees_REST );
---

***---------------------------------------------------------------***
