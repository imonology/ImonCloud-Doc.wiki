Account
---------------------------------------------------------------

[admin.addUser(i_data, o_onDone, o_onFail)](#accountadminadduseri_data-o_ondone-o_onfail) -- 創造使用者帳號

[admin.deleteUser(i_data, o_onDone, o_onFail)](#) -- 管理者刪除用戶		

[admin.listUser(o_onDone, o_onFail)](#) -- 管理者取得所有使用者列表				

[admin.setUserPassword(i_data, o_onDone, o_onFail)](#)  -- 管理者修改用戶密碼	

[admin.setUserPermission(i_data, o_onDone, o_onFail)](#) -- 管理者修改用戶權限

[admin.resetAdminPassword(o_onDone, o_onFail)](#) -- 管理者忘記密碼

[admin.setAdminPassword(i_data, o_onDone, o_onFail)](#) -- 管理者 - 重設密碼

[group.list(o_onDone, o_onFail)](#)  -- 管理者取得所有群組列表

[group.add(i_data, o_onDone, o_onFail)](#) -- 管理者新增群組

[group.delete(i_data, o_onDone, o_onFail)](#) -- 管理者刪除群組

[group.listUsers(i_data, o_onDone, o_onFail)](#) -- 管理者取得群組內使用者

[group.listDevice(i_data, o_onDone, o_onFail)](#) -- 管理者取得群組內設備

[group.addDevice(i_data, o_onDone, o_onFail)](#) -- 管理者新增群組設備

[group.deleteDevice(i_data, o_onDone, o_onFail)](#) -- 管理者刪除群組設備

[group.addUser(i_data, o_onDone, o_onFail)](#) -- 管理者新增群組使用者

[group.deleteUser(i_data, o_onDone, o_onFail)](#) -- 管理者刪除群組使用者

[group.setBulkDevice(i_data, o_onDone, o_onFail)](#) -- 管理者重設群組設備

[group.setDevice(i_data, o_onDone, o_onFail)](#) -- 管理者修改設備名稱

[user.login(i_data, i_connObj, o_onDone, o_onFail)](#) -- 登入帳號

[user.logout(i_connObj, o_onDone, o_onFail)](#) -- 登出帳號

[user.setInfo(i_data, i_strAccount, o_onDone, o_onFail)](#) -- 使用者設定帳號資訊

[user.setPassword(i_data, i_strAccount, o_onDone, o_onFail)](#) -- 修改密碼

[user.getPermission(i_strAccount, o_onDone, o_onFail)](#) -- 使用者查看帳號權限

[user.listGroup(i_data, i_strAccount, o_onDone, o_onFail)](#)  -- 使用者查看所在哪些群組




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
   變數說明: 1(成功)，-1(失敗)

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

***---------------------------------------------------------------***

###Account.admin.deleteUser (i_data, o_onDone, o_onFail);

功能說明：刪除帳號

變數說明：

 + 傳入(input)

變數名稱: i_data

變數類型: object

變數說明:
    l_data = 
        {
            strAccount:帳號,
        }

 + 傳出(output)
變數名稱: bRetun
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.admin.deleteUser(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_deleteUser ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_deleteUser", { 'bRetun': ii_data.bRetun });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_deleteUser() 失敗! ");
            i_event.done("Account_admin_deleteUser", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.admin.listUser (i_data, o_onDone, o_onFail);

功能說明：取得使用者列表

變數說明：

 + 傳入(input)
無

 + 傳出(output)
變數名稱: l_strUserAr
   變數類型: Array
   變數說明: 使用者帳號陣列

 + 回傳(return)
無

 + 範例:
---
    Account.admin.listUser(
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_listUser ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_listUser", { 'strUserAr': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_listUser() 失敗! ");
            i_event.done("Account_admin_listUser", { 'strUserAr': null });
        });
---

***---------------------------------------------------------------***

###Account.admin.setUserPassword (i_data, o_onDone, o_onFail);

功能說明：管理者修改用戶密碼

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
變數名稱: bRetun
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.admin.setUserPassword(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_setUserPassword ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_setUserPassword", { 'bRetun': ii_data.bRetun });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_setUserPassword() 失敗! ");
            i_event.done("Account_admin_setUserPassword", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Admin.prototype.setUserPermission (i_data, o_onDone, o_onFail);

功能說明：設定使用者權限

變數說明：

 + 傳入(input)

變數名稱: i_data

變數類型: object

變數說明:
    l_data = 
        {
            'strAccount'://帳號,
            'bVideo':           //控制錄影權限
            'bPlayback':        //操作回放權限
            'bMoveScale':       //設備位移縮放
            'bAdjustment':      //影像調整權限
            'bSoundOutput':     //聲音輸出
            'bSetDate':         //設定日期時間
            'bSetDeviceName':   //設定設備名稱
            'bSetFPS':          //設定FPS
            'bSetSubtitle':     //設定字幕打印
            'bAlertEvent':      //警報事件處理
            'bBackup':          //下載備份權限
            'bPhotograph':      //拍照畫面權限
            'bUpdate':          //軟體更新權限
            'bLogin':           //登入系統權限
        }

 + 傳出(output)
變數名稱: bRetun
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.admin.setUserPermission(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_setUserPermission ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_setUserPermission", { 'bRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_setUserPermission() 失敗! ");
            i_event.done("Account_admin_setUserPermission", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.admin.resetAdminPassword (i_data, o_onDone, o_onFail);

功能說明：管理者 - 忘記密碼

變數說明：

 + 傳入(input)
無

 + 傳出(output)
變數名稱: l_obj
   變數類型: Object
   變數說明: l_obj = {'strVersion': 版本號, 'strCustomerService': 客服電話};

 + 回傳(return)
無

 + 範例:
---
    Account.admin.resetAdminPassword(
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_resetAdminPassword ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_resetAdminPassword", { 'objVersionData': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_resetAdminPassword() 失敗! ");
            i_event.done("Account_admin_resetAdminPassword", { 'objVersionData': null });
        });
---

***---------------------------------------------------------------***

###Account.admin.setAdminPassword(i_data, o_onDone, o_onFail);

功能說明：管理者 - 重設密碼

變數說明：

 + 傳入(input)
變數名稱: i_data

變數類型: object

變數說明:
    l_data = 
        {
            strNewPassword:新密碼,
        }

 + 傳出(output)
變數名稱: bRetun
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.admin.setAdminPassword(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_admin_setAdminPassword ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_setAdminPassword", { 'bRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_setAdminPassword() 失敗! ");
            i_event.done("Account_admin_setAdminPassword", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.list(i_data, o_onDone, o_onFail);

功能說明：取得群組列表

變數說明：

 + 傳入(input)
無

 + 傳出(output)
變數名稱: l_strGroupsAr
   變數類型: Array
   變數說明: 群組名稱陣列

 + 回傳(return)
無

 + 範例:
---
    Account.group.list(
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_list ii_data", ii_data);
            //回傳
            i_event.done("Account_group_list", { 'strGroupsAr': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_list() 失敗! ");
            i_event.done("Account_group_list", { 'strGroupsAr': null });
        });
---

***---------------------------------------------------------------***

###Account.group.add(i_data, o_onDone, o_onFail);

功能說明：新增群組

變數說明：

 + 傳入(input)
變數名稱: l_data 
   變數類型: Object
   變數說明:     l_data = 
        {
            strGroupsName:群組名稱,
        }

 + 傳出(output)
變數名稱: 沒有定義
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.group.add(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_add ii_data", ii_data);
            //回傳
            i_event.done("Account_group_add", { 'bRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_add() 失敗! ");
            i_event.done("Account_group_add", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.delete(i_data, o_onDone, o_onFail);

功能說明：刪除群組

變數說明：

 + 傳入(input)
變數名稱: l_data 
   變數類型: Object
   變數說明:     l_data = 
        {
            strGroupsName:群組名稱,
        }

 + 傳出(output)
變數名稱: 沒有定義
   變數類型: bool
   變數說明: 是否成功

 + 回傳(return)
無

 + 範例:
---
    Account.group.delete(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_delete ii_data", ii_data);
            //回傳
            i_event.done("Account_group_delete", { 'bRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_delete() 失敗! ");
            i_event.done("Account_group_delete", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.listUsers(i_data, o_onDone, o_onFail);

功能說明：取得使用者列表

變數說明：

 + 傳入(input)
變數名稱: l_data 
   變數類型: Object
   變數說明:     l_data = 
        {
            strGroupsName:群組名稱,
        }

 + 傳出(output)
變數名稱: l_strUserAr
   變數類型: Array
   變數說明: 使用者帳號陣列

 + 回傳(return)
無

 + 範例:
---
    Account.group.listUsers(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_listUsers ii_data", ii_data);
            //回傳
            i_event.done("Account_group_listUsers", { 'strGroupsUserAr': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_listUsers() 失敗! ");
            i_event.done("Account_group_listUsers", { 'strGroupsUserAr': null });
        });
---

***---------------------------------------------------------------***

###Account.group.listDevice(i_data, o_onDone, o_onFail);

功能說明：取得設備列表

變數說明：

 + 傳入(input)
變數名稱: l_data 
   變數類型: Object
   變數說明:     l_data = 
        {
            strGroupsName:群組名稱,
        }

 + 傳出(output)
變數名稱: l_strDeviceAr
   變數類型: Array
   變數說明: 設備名稱陣列

 + 回傳(return)
無

 + 範例:
---
    Account.group.listDevice(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_listDevice ii_data", ii_data);
            //回傳
            i_event.done("Account_group_listDevice", { 'strGroupsDeviceAr': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_listDevice() 失敗! ");
            i_event.done("Account_group_listDevice", { 'strGroupsDeviceAr': null });
        });
---
