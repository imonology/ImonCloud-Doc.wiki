WebRTC
---------------------------------------------------------------

[init(i_kmsServerURL, i_callback)](#initi_kmsserverurl-i_callback) -- 初始化 KMS工具

[newStream(i_strUrl, i_callback)](#newstreami_strurl-i_callback) -- 新增串流

[delStream(i_vid, i_callback)](#delstreami_vid-i_callback) -- 刪除串流		

[start(i_vid, i_connID, i_sdpOffer, i_callback)](#starti_vid-i_connid-i_sdpoffer-i_callback) -- 播放串流
		
[clear(i_connID)](#cleari_connid) -- 釋放 WEBRTC 資源 

[listStream()](#liststream)  -- 取得串流列表

[getStreamById(i_vid)](#getstreambyidi_vid) -- 取得指定串流資料



***---------------------------------------------------------------***

###init(i_kmsServerURL, i_callback);

功能說明：初始化 KMS工具

變數說明：

 + 傳入(input)

  變數名稱: i_kmsServerURL

  變數類型: string

  變數說明: KMS SERVER 的URL

 + 傳出(output)

  無

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.WebRTC.init("http://xxxxx.xxxx.xx");
---

***---------------------------------------------------------------***

###newStream(i_strUrl, i_callback);

功能說明：新增串流

變數說明：

 + 傳入(input)

  變數名稱: i_strUrl

  變數類型: string

  變數說明: 串流網址

 + 傳出(output)

  變數名稱: callback( error, 影像ID )

  變數類型: 

  變數說明: error = null(沒錯誤)，error != null(發生錯誤)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.WebRTC.newStream(tempUrl ,function ( error , o_id  ){
	});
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

  變數名稱: callback( ( error , o_state ) )

  變數類型: 

  變數說明: error = null(沒錯誤)，error != null(發生錯誤)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.WebRTC.delStream(tempVid, function ( error , o_state ){
	});
---

***---------------------------------------------------------------***

###start(i_vid, i_connID, i_sdpOffer, i_callback);

功能說明：播放串流

變數說明：

 + 傳入(input)

  變數名稱: i_vid

  變數類型: string

  變數說明: 影像ID

  變數名稱: i_connID

  變數類型: string

  變數說明: 連線ID

  變數名稱: i_sdpOffer

  變數類型: 

  變數說明: 

 + 傳出(output)

  變數名稱: callback( error, sdpAnswer )

  變數類型: 

  變數說明: error = null(沒錯誤)，error != null(發生錯誤)

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.WebRTC.start(tempVID, i_connID, tempSdpOffer ,
		function(error, sdpAnswer)
                {
		}
	 });
---

***---------------------------------------------------------------***

###clear(i_connID);

功能說明：釋放 WEBRTC 資源 

變數說明：

 + 傳入(input)

  變數名稱: i_connID

  變數類型: string

  變數說明: 連線ID

 + 傳出(output)

  無

 + 回傳(return)

  無

 + 範例:
---
	IC.Video.WebRTC.clear(i_connID);
---

***---------------------------------------------------------------***
###listStream();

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
	var l_streamAr = IC.Video.WebRTC.listStream();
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

  變數名稱: 未定義

  變數類型: Object

  變數說明: 串流資料

 + 回傳(return)

  無

 + 範例:
---
	var l_objStream = IC.Video.WebRTC.getStreamById(l_vid);
---

***---------------------------------------------------------------***