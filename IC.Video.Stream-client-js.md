**TOC**
新增移除 Stream 來源  
- [new ( args, cb )](#new)	-- 新增影音串流來源 (目前前端不使用)  
- [del ( streamID, cb )](#del)	-- 刪除影音串流來源 (目前前端不使用)  
啟用、停用串流  
- [enable ( streamID, cb )](#enable)	-- 啟用影音串流 (目前前端不使用)  
- [disable ( streamID, cb )](#disable)	-- 停用影音串流 (目前前端不使用)  
開始播放、停止播放串流  
- [start ( streamID, player, cb )](#start)	-- 開始播放串流  
- [stop ( streamID, cb )](#stop)	-- 停止播放串流 (並釋放針對此 client 的 WebRTC 資源)  
其他功能  
[info ( streamIDs )](#info)	-- 取得串流資訊

---------------------------------------------------------------

# IC.Video.Stream (Client side library)
Client side (Viewer / Web) 使用的 Stream 函式庫

---------------------------------------------------------------

## SYNOPSIS

	var streamID = document.getElementById('vid').value;
	var videoTagPlayer = document.getElementById('video');
	
	// Stream should already been added and enabled by server.
	
	IC.Video.Stream.start(
		streamID,
		videoTagPlayer,
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);
	
	IC.Video.Stream.stop(
		streamID,
		videoTagPlayer,
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);
	

---------------------------------------------------------------

## ATTRIBUTES

None.

---------------------------------------------------------------

## METHODS


### new
新增影音串流來源(目前前端不使用)

*new( args, cb )*

	var originSource = document.getElementById('address').value; // 'rtsp://10.20.30.40:554/video1.sdp';
	IC.Video.Stream.new(
		{ type: 'rtsp', source: originSource},
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);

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

### del
移除影音串流來源(目前前端不使用)

*del( streamID, cb )*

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

[enable( streamID, cb )](#enable)	-- 啟用影音串流(目前前端不使用)

***---------------------------------------------------------------***

[disable( streamID, cb )](#disable)	-- 停用影音串流(目前前端不使用)

***---------------------------------------------------------------***



### start
開始播放串流

*start( streamID, player, cb )*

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

### stop
停止播放串流（並釋放針對此 client 的 WebRTC 資源）

**stop( streamID, cb )**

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

### info
取得串流列表

**info(streamIDs, cb);**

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
	IC.Video.Stream.getInfo( [], procees_REST );
	IC.Video.Stream.getInfo( [document.getElementById('vid').value],
	procees_REST );
---

***---------------------------------------------------------------***
