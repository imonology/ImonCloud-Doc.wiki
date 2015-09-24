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
- [info ( streamIDs )](#info)	-- 取得串流資訊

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
新增影音串流來源 (目前前端不使用)

*new( args, cb )*

	var originSource = document.getElementById('address').value;
	// 'rtsp://10.20.30.40:554/video1.sdp';
	
	IC.Video.Stream.new(
		{ type: 'rtsp', source: originSource},
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);

- input  
args should contain at least **type** and **source**.  
type currently supports **rtsp** and **custom**.  
If **type: 'custom'**, you must add **format: {}** in args.
- callback  
- return  
None.


### del
移除影音串流來源 (目前前端不使用)

*del( streamID, cb )*

	var streamID = document.getElementById('vid').value;	// string
	IC.Video.Stream.del(
		streamID,
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);

- input  
- callback  
- return  
None.


### enable
啟用影音串流 (目前前端不使用)

*enable( streamID, cb )*


### disable
停用影音串流 (目前前端不使用)

disable( streamID, cb )


### start
開始播放串流

*start( streamID, player, cb )*

	var streamID = document.getElementById('vid').value;	// string
	var player = document.getElementById('video');	// video tag object
	IC.Video.Stream.start(
		streamID,
		player,
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);

You must have a video object.
- input  
- callback  
- return  
None.


### stop
停止播放串流 (並釋放針對此 client 的 WebRTC 資源)

*stop( streamID, cb )*

	var streamID = document.getElementById('vid').value;	// string
	var player = document.getElementById('video');	// video tag object
	IC.Video.Stream.stop(
		streamID,
		player,
		function ( err, ret ) {
			// ret === { type: 'xxx', originSource: 'xxx', streamID: 'xxx' }
		}
	);

You must have a video object currently streaming.
- input  
- callback  
- return  
None.


### info
取得串流列表

*info(streamIDs, cb);*

	var streamID_1 = [document.getElementById('vid').value];
	var streamIDs = ['streamID_1', 'streamID_2', 'streamID_3'];
	
	IC.Video.Stream.getInfo( [], function () {} );	// return all streams
	IC.Video.Stream.getInfo(
		streamIDs,
		function ( err, ret ) {
			// ret === [
			//	{ type: 'xxx', originSource: 'xxx', streamID: 'xxx' },
			//]
		}
	);

- input  
If **streamIDs** is an empty array, return all streams info.
Otherwise return specified streams.
- callback  
- return  
None.
