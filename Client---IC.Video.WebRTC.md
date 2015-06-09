WebRTC
---------------------------------------------------------------

[newStream(i_strUrl, i_callback)](#newstreami_strurl-i_callback) -- 新增串流

[delStream(i_vid, i_callback)](#delstreami_vid-i_callback) -- 刪除串流		

[start(i_vid, i_uid, i_objVideo, i_callback)](#starti_vid-i_uid-i_objVideo-i_callback) -- 播放串流
		
[clear(i_uid)](#cleari_uid) -- 釋放 WEBRTC 資源 

[listStream()](#liststream)  -- 取得串流列表

[getStreamById(i_vid)](#getstreambyidi_vid) -- 取得指定串流資料



***---------------------------------------------------------------***

###newStream(i_strUrl, i_callback);

功能說明：新增串流

變數說明：

 + 傳入(input)

  變數名稱: i_strUrl

  變數類型: string

  變數說明: 串流網址

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
    IC.Video.WebRTC.newStream( document.getElementById('address').value, procees_REST );
---
***---------------------------------------------------------------***

###delStream(i_vid, i_callback);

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
  IC.Video.WebRTC.deleteStream( document.getElementById('vid').value, procees_REST );
---

***---------------------------------------------------------------***

###start(i_vid, i_uid, i_objVideo, i_callback);

功能說明：播放串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

  變數名稱: i_uid

  變數類型: string

  變數說明: 使用者ID

  變數名稱: i_objVideo

  變數類型: 網頁上須先有空的VIDEO物件

  變數說明: 
---
  <video id="video" poster="./img/transparent-1px.png" width="480px" height="360px" autoplay="" style="background: url(http://src.imoncloud.com:37904/web/img/spinner.gif) 50% 50% no-repeat transparent;"></video>
---

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
  IC.Video.WebRTC.start( document.getElementById('vid').value, 'i_uid', document.getElementById('video'),     procees_REST );
---

***---------------------------------------------------------------***

###clear(i_uid);

功能說明：釋放 WEBRTC 資源 

變數說明：

 + 傳入(input)

  變數名稱: i_uid

  變數類型: string

  變數說明: 使用者ID

 + 傳出(output)

  無

 + 回傳(return)

  無

 + 範例:
---
  IC.Video.WebRTC.clear('i_uid');
---

***---------------------------------------------------------------***

###listStream();

功能說明：取得串流列表

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: callback( type, res )

  變數類型: 

  變數說明: type : (封包名稱)，res : (串流資料)

 + 回傳(return)

  無

 + 範例:
---
  IC.Video.WebRTC.listStream( procees_REST );
---

***---------------------------------------------------------------***

###getStreamById(i_vid);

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
  IC.Video.WebRTC.getStreamById( document.getElementById('vid').value, procees_REST );
---

***---------------------------------------------------------------***