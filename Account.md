Account
---------------------------------------------------------------


[admin.addUser()](#accountadminaddUser) -- 創造使用者帳號

[createToken()](#icutilitycreatetoken)	-- 建立新的 Token			

[createID()](#icutilitycreateid)	-- 建立新的 ID				

[getTrimedByteStringByLength(pString,trimedByteSz)](#icutilitygettrimedbytestringbylengthpstringtrimedbytesz)  -- 獲得 Btye String 	

[clone(oldObject,level)](#icutilitycloneoldobjectlevel) -- Clone 物件

[asyncCall(callback)](#icutilityasynccallcallback) -- Callback 功能

[safeCall(callback)](#icutilitysafecallcallback) -- Callback 功能 -- 有防呆機制，使用callback，建議使用

[timeoutCall(callback,timeout,msg)](#icutilitytimeoutcallcallbacktimeoutmsg)  -- timeOut Callback 功能

[getLocalIP(onDone)](#icutilitygetlocalipondone) -- 獲取 LOCAL IP 

[getLocalDomain()](#icutilitygetlocaldomain) -- 獲取 LOCAL Domain 

[HTTPpost(url_request,data_obj,onDone,content_type,encoding)](#icutilityhttpposturl_requestdata_objondonecontent_typeencoding) -- HTTP POST 功能

[HTTPget(url,onDone)](#icutilityhttpgeturlondone) -- HTTP GET 功能

[convertJSON(data)](#icutilityconvertjsondata) -- String To Json

[convertString(obj)](#icutilityconvertstringobj) -- Json To String

[emailText(msg,onSuccess,onFail)](#icutilityemailtextmsgonsuccessonfail) -- 發送EMAIL 功能。

[userSettings(section,name)](#icutilityusersettingssectionname) -- 回傳      g_settings[section];  g_settings[section][name];

[getDateTimeString()](#icutilitygetdatetimestring) -- 回傳時間STRING。例如 200112312359000(年月日十分秒毫秒)

[validatePath(path)](#icutilityvalidatepathpath) -- 檢查 Path 是否存在

[dumpError(err)](#icutilitydumperrorerr) -- 加工 錯誤訊息。

[notifyAdmin](#icutilitynotifyadmin) -- 傳送EMAIL 給 admin 。

[isPortOpen(port,onResponse)](#icutilityisportopenportonresponse) -- 檢查 PORT 是否開啟中	

[getSystemInfo()](#icutilitygetsysteminfo) -- 獲得系統資訊

[hash(data,type)](#icutilityhashdatatype) -- hash 功能 

[localISOString(date,includeSeconds)](#icutilitylocalisostringdateincludeseconds)  -- ISO 時間資料  TO STRING  -- yyyy-mm-ddThh:mm:ss

[isBinary(str)](#icutilityisbinarystr) -- 檢查 str 是否為 Binary

[getLocalPort(onDone,name)](#icutilitygetlocalportondonename) -- 獲得 Local Port 

[getEntryServer(secured)](#icutilitygetentryserversecured) -- 獲得 SERVER URL 

[mixin()](#icutilitymixin) -- mix two objects into same object -- require('utils-merge') -- 無說明

[readJSON(path,onDone)](#icutilityreadjsonpathondone) --開檔案，讀取JSON 格式

[readFile(path,onDone)](#icutilityreadfilepathondone) --開檔案，讀取資料		

[writeFile(path,file,onDone)](#icutilitywritefilepathfileondone) -- 寫入檔案

[readSystemConfig(onDone)](#icutilityreadsystemconfigondone)	-- read ImonCloud config -- 無說明

[writeSystemConfig(file,onDone)](#icutilitywritesystemconfigfileondone)--  write ImonCloud config -- 無說明

[getDateTimeJson(date)](#icutilitygetdatetimejsondate) -- 獲得 DATE JSON 格式 

[getDateTimeTS(arg)](#icutilitygetdatetimetsarg) -- 獲得 DATE STRING 格式  yyyymmdd-hhmmss

[cleanArray(arg)](#icutilitycleanarrayarg) -- 清空 ARRAY

[findFiles(arg)](#icutilityfindfilesarg) -- 開啟檔案清單 arg[path,onDone,sortOption,rexmatch ,ctime{start,end} , mtime{start,end},reverse ,limit,outputFilenameOnly]

[mkdirParent(dirPath,mode,callback) ](#icutilitymkdirparentdirpathmodecallback) -- 建立 mkdir ,		fsmkdir(dirPath,mode, callback )

[whichPartition(arg)](#icutilitywhichpartitionarg) arg = path array



***---------------------------------------------------------------***

###Account.admin.addUser(i_data, o_onDone, o_onFail);

功能說明：創造使用者帳號

變數說明：

 + 傳入(input)

變數名稱: i_data

變數類型: object

變數說明:
i_data = {
        strAccount:帳號,
   strPassword:密碼
};

 + 傳出(output)
變數名稱: iRetun
   變數類型: int
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.admin.addUser(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_addUserii_data", ii_data);
            //回傳
            i_event.done("Account_admin_addUser", { 'iRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_addUser() 失敗! ");
            i_event.done("Account_admin_addUser", { 'iRetun': -100 });
        });
---

---------------------------------------------------------------