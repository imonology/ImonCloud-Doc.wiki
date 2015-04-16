IC.Utility API列表
---------------------------------------------------------------

[createUUID()](#IC.Utility.createUUID) -- 建立新的 UUID

[createToken()](#IC.Utility.createToken)	-- 建立新的 Token			

[createID()](#IC.Utility.createID)	-- 建立新的 ID				

[getTrimedByteStringByLength(pString, trimedByteSz)](#IC.Utility.getTrimedByteStringByLength)  -- 獲得 Btye String 	

[clone(oldObject, level)](#IC.Utility.clone) -- Clone 物件

[asyncCall(callback)](#IC.Utility.asyncCall) -- Callback 功能

[safeCall(callback)](#IC.Utility.safeCall) -- Callback 功能 -- 有防呆機制，使用callback，建議使用

[timeoutCall(callback, timeout, msg)](#IC.Utility.timeoutCall)  -- timeOut Callback 功能

[getLocalIP(onDone)](#IC.Utility.getLocalIP) -- 獲取 LOCAL IP 

[getLocalDomain()](#IC.Utility.getLocalDomain) -- 獲取 LOCAL Domain 

[HTTPpost(url_request, data_obj, onDone, content_type, encoding)](#IC.Utility.HTTPpost) -- HTTP POST 功能

[HTTPget(url, onDone)](#IC.Utility.HTTPget) -- HTTP GET 功能

[convertJSON(data)](#IC.Utility.convertJSON) -- String To Json

[convertString(obj)](#IC.Utility.convertString) -- Json To String

[emailText(msg, onSuccess, onFail)](#IC.Utility.emailText) -- 發送EMAIL 功能。

[userSettings(section,name)](#IC.Utility.userSettings) -- 回傳      g_settings[section];  g_settings[section][name];

[getDateTimeString()](#IC.Utility.getDateTimeString) -- 回傳時間STRING。例如 200112312359000(年月日十分秒毫秒)

[validatePath(path)](#IC.Utility.validatePath) -- 檢查 Path 是否存在

[dumpError(err)](#IC.Utility.dumpError) -- 加工 錯誤訊息。

[notifyAdmin](#IC.Utility.notifyAdmin) -- 傳送EMAIL 給 admin 。

[isPortOpen(port, onResponse)](#IC.Utility.isPortOpen) -- 檢查 PORT 是否開啟中	

[getSystemInfo()](#IC.Utility.getSystemInfo) -- 獲得系統資訊

[hash(data, type)](#IC.Utility.hash) -- hash 功能 

[localISOString(date, includeSeconds)](#IC.Utility.localISOString)  -- ISO 時間資料  TO STRING  -- yyyy-mm-ddThh:mm:ss

[isBinary(str)](#IC.Utility.isBinary) -- 檢查 str 是否為 Binary

[getLocalPort(onDone, name)](#IC.Utility.getLocalPort) -- 獲得 Local Port 

[getEntryServer(secured)](#IC.Utility.getEntryServer) -- 獲得 SERVER URL 

[mixin()](#IC.Utility.mixin) -- mix two objects into same object -- require('utils-merge') -- 無說明

[readJSON(path, onDone)](#IC.Utility.readJSON) --開檔案，讀取JSON 格式

[readFile(path, onDone)](#IC.Utility.readFile) --開檔案，讀取資料		

[writeFile(path, file, onDone)](#IC.Utility.writeFile) -- 寫入檔案

[readSystemConfig(onDone)](#IC.Utility.readSystemConfig)	-- read ImonCloud config -- 無說明

[writeSystemConfig(file, onDone)](#IC.Utility.writeSystemConfig)--  write ImonCloud config -- 無說明

[getDateTimeJson(date)](#IC.Utility.getDateTimeJson) -- 獲得 DATE JSON 格式 

[getDateTimeTS(arg)](#IC.Utility.getDateTimeTS) -- 獲得 DATE STRING 格式  yyyymmdd-hhmmss

[cleanArray(arg)](#IC.Utility.cleanArray) -- 清空 ARRAY

[findFiles(arg)](#IC.Utility.findFiles) -- 開啟檔案清單 arg[path,onDone,sortOption,rexmatch , ctime{start,end} ,  mtime{start,end},reverse ,limit,outputFilenameOnly]

[mkdirParent(dirPath, mode, callback) ](#IC.Utility.mkdirParent) -- 建立 mkdir , 		fs.mkdir(dirPath, mode,  callback )

[whichPartition(arg)](#IC.Utility.whichPartition) arg = path array


***--------------------------------***





