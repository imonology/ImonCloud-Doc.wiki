
[createUUID()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.createUUID) -- 建立新的 UUID

[createToken()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.createToken)	-- 建立新的 Token			

[createID()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.createID)	-- 建立新的 ID				

[getTrimedByteStringByLength(pString, trimedByteSz)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getTrimedByteStringByLength)  -- 獲得 Btye String 	

[clone(oldObject, level)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.clone) -- Clone 物件

[asyncCall(callback)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.asyncCall) -- Callback 功能

[safeCall(callback)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.safeCall) -- Callback 功能 -- 有防呆機制，使用callback，建議使用

[timeoutCall(callback, timeout, msg)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.timeoutCall)  -- timeOut Callback 功能

[getLocalIP(onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getLocalIP) -- 獲取 LOCAL IP 

[getLocalDomain()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getLocalDomain) -- 獲取 LOCAL Domain 

[HTTPpost(url_request, data_obj, onDone, content_type, encoding)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.HTTPpost) -- HTTP POST 功能

[HTTPget(url, onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.HTTPget) -- HTTP GET 功能

[convertJSON(data)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.convertJSON) -- String To Json

[convertString(obj)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.convertString) -- Json To String

[emailText(msg, onSuccess, onFail)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.emailText) -- 發送EMAIL 功能。

[userSettings(section,name)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.userSettings) -- 回傳      g_settings[section];  g_settings[section][name];

[getDateTimeString()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getDateTimeString) -- 回傳時間STRING。例如 200112312359000(年月日十分秒毫秒)

[validatePath(path)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.validatePath) -- 檢查 Path 是否存在

[dumpError(err)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.dumpError) -- 加工 錯誤訊息。

[notifyAdmin](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.notifyAdmin) -- 傳送EMAIL 給 admin 。

[isPortOpen(port, onResponse)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.isPortOpen) -- 檢查 PORT 是否開啟中	

[getSystemInfo()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getSystemInfo) -- 獲得系統資訊

[hash(data, type)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.hash) -- hash 功能 

[localISOString(date, includeSeconds)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.localISOString)  -- ISO 時間資料  TO STRING  -- yyyy-mm-ddThh:mm:ss

[isBinary(str)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.isBinary) -- 檢查 str 是否為 Binary

[getLocalPort(onDone, name)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getLocalPort) -- 獲得 Local Port 

[getEntryServer(secured)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getEntryServer) -- 獲得 SERVER URL 

[mixin()](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.mixin) -- mix two objects into same object -- require('utils-merge') -- 無說明

[readJSON(path, onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.readJSON) --開檔案，讀取JSON 格式

[readFile(path, onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.readFile) --開檔案，讀取資料		

[writeFile(path, file, onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.writeFile) -- 寫入檔案

[readSystemConfig(onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.readSystemConfig)	-- read ImonCloud config -- 無說明

[writeSystemConfig(file, onDone)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.writeSystemConfig)--  write ImonCloud config -- 無說明

[getDateTimeJson(date)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getDateTimeJson) -- 獲得 DATE JSON 格式 

[getDateTimeTS(arg)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.getDateTimeTS) -- 獲得 DATE STRING 格式  yyyymmdd-hhmmss

[cleanArray(arg)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.cleanArray) -- 清空 ARRAY

[findFiles(arg)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.findFiles) -- 開啟檔案清單 arg[path,onDone,sortOption,rexmatch , ctime{start,end} ,  mtime{start,end},reverse ,limit,outputFilenameOnly]

[mkdirParent(dirPath, mode, callback) ](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.mkdirParent) -- 建立 mkdir , 		fs.mkdir(dirPath, mode,  callback )


[whichPartition(arg)](https://github.com/imonology/ImonCloud-Doc/wiki/IC.Utility.whichPartition) arg = path array

