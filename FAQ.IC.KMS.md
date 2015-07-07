
***[IC.KMS](IC.KMS)***

#FAQ

##關於使用 IC.KMS

使用前需要安裝 Kurento Media Server

安裝方式，請至 Kurento 

[Kurento官方網站] (http://www.kurento.org/docs/current/installation_guide.html)

[Kurento官方FAQ](http://www.kurento.org/docs/current/faq.html)


預設 Kurento Media Server  HOST 

ws_uri = "ws://localhost:8888/kurento";


## 連接其他 主機的 Kurento Media Server

須知道  其他主機的  Kurento Media Server  HOST

然後使用  IC.KMS.init();

`IC.KMS.init({ url : "ws://xxxxx.xxxx.xx" , sysCallback : sysCallbackFunctoin } ,function (err) {} ) ;`

`functoin sysCallbackFunctoin ( obj ) { }`

細節請看[IC.KMS](IC.KMS)


## 沒影像處理方式

###1. 確認機器 Kurento Media Server 是否運作

service kurento-media-server {start|stop|restart|status}

###2. 確認機器 是否正常執行 IC.KMS.init()

`IC.KMS.init({ url : "ws://xxxxx.xxxx.xx" , sysCallback : sysCallbackFunctoin } ,function (err) {} ) ;`


### 3.確認傳入VID 是否正確 ， 檢查錯誤訊息

`IC.Video.Stream.start( VID , callback );`

Stream_start  ERROR Error: Connection error ===  kurento server fail


正常 kurento 運作流程  LOG

Created SDP offer

Local description set

ICE negotiation completed

SDP answer received, setting remote description

出現影像


### 4.仍人無畫面， 重開lobby。



##  設定 錄影資料 權限  

預設 為 nobody 狀態

需要設定權限為自己的改法

cd etc/default

vi kurento-media-server

設定以下資訊

45 whom the daemons should run as

46 DAEMON_USER=nobody

DAEMON_USER=xxxxxx

