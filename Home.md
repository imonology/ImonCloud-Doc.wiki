# Server Side API
+ [IC.Utility](IC.Utility)
    + 通用工具

+ [IC.State](IC.State)
    + 全域狀態 (變數) 使用

+ [IC.Callback](IC.Callback)
    + 特定系統事件處理 (server start/stop, user connect/disconnect 等等)

+ [IC.Component](IC.Component)
    + 系統模組啟用

+ [IC.Module](IC.Module)
    + 可客製化模組

+ [IC.Comm](IC.Comm)
    + 通訊層 (publish/subscribe 機制)

+ [IC.Console](IC.Console)
    + 

+ [IC.Execute](IC.Execute)
    + 

+ [IC.Handler](IC.Handler)
    + 

+ [IC.JobQueue](IC.JobQueue)
    + 

+ [IC.Report](IC.Report)
    + 

+ [IC.Require](IC.Require)
    + 

+ [IC.RPC](IC.RPC)
    + 

+ [IC.Script](IC.Script)
    + 


+ [IC.Standalone](IC.Standalone)
    + 

+ [IC.storage](IC.storage)
    + 

+ [IC.DB](IC.DB)
    + 使用DB功能

+ [IC.Video](IC.Video)
    + 

+ [IC.Schedule](IC.Schedule)
    + 

+ [IC.EventManager](IC.EventManager)
    + 

+ [IC.Location](IC.Location)
    + 

+ [IC.REST](IC.REST)
    + 

+ [IC.SocketIO](IC.SocketIO)
    + 

+ [IC.SockJS](IC.SockJS)
    + 

+ [IC.SNS](IC.SNS)
    + 

+ [IC.Payment](IC.Payment)
    + 

+ [IC.Notify](IC.Notify)
    + 

+ [IC.Stat](IC.Stat)
    + 

+ [IC.StreamManager](IC.StreamManager)
    + 

+ [IC.Sync](IC.Sync)
    + 

+ [IC.Proxy](IC.Proxy)
    + 

+ [IC.User](IC.User)
    + 

+ [IC.KMS](IC.KMS)
    + 使用 Kurento 相關工具

+ [FAQ.IC.KMS](FAQ.IC.KMS)
    + IC.KMS FAQ

+ [Account](Account)
    + 使用 帳號權限 相關工具

+ [Event](Event)
    + 使用 事件觸發 相關工具

+ [RecordTrigger](RecordTrigger)
    + 使用 觸發錄影 相關工具

+ [RecordPlayback](RecordPlayback)
    + 使用 回放錄影 相關工具

+ [IC.Video.Stream](IC.Video.Stream)
    + 即時影像播放 相關工具

+ [IC.Video.Record](IC.Video.Record)
    + 基本錄影回放 相關工具

# Client Side API

<!---必要工具--->

HTML 必須掛載  `<script src="/lib/kurento_tools/require_Tool.js"></script>`

`<script> `內加入 IC socket 功能

`IC.setSocketServer({port: base_port,  onDone: onConnected});`

`function onConnected () { `

`IC.subscribe('kurento', 0 , onMessage);`

`IC.sendEvent('getWebID',{} , procees_GET_WEBID );`

`}`

+ [IC.REST](IC.REST-client-js)
    + Client-side javascript REST binding

+ [IC.Video](IC.Video-client-js)
    + Client-side javascript REST binding for Video

+ [IC.Video.Stream](IC.Video.Stream-client-js)
    + Client-side javascript

+ [IC.Video.Record](IC.Video.Record-client-js)
    + Client-side javascript

車牌辨識

https://github.com/imonology/ImonCloud-Doc/wiki/openalpr