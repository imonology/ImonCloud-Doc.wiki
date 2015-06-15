Account
---------------------------------------------------------------

[admin.addUser(i_data, o_onDone, o_onFail)](#accountadminadduseri_data-o_ondone-o_onfail) -- 創造使用者帳號

[admin.deleteUser(i_data, o_onDone, o_onFail)](#accountadmindeleteuser-i_data-o_ondone-o_onfail) -- 管理者刪除用戶		

[admin.listUser(o_onDone, o_onFail)](#accountadminlistuser-o_ondone-o_onfail) -- 管理者取得所有使用者列表				

[admin.setUserPassword(i_data, o_onDone, o_onFail)](#accountadminsetuserpassword-i_data-o_ondone-o_onfail)  -- 管理者修改用戶密碼	

[admin.setUserPermission(i_data, o_onDone, o_onFail)](#adminprototypesetuserpermission-i_data-o_ondone-o_onfail) -- 管理者修改用戶權限

[admin.resetAdminPassword(o_onDone, o_onFail)](#accountadminresetadminpassword-o_ondone-o_onfail) -- 管理者忘記密碼

[admin.setAdminPassword(i_data, o_onDone, o_onFail)](#accountadminsetadminpasswordi_data-o_ondone-o_onfail) -- 管理者 - 重設密碼

[group.list(o_onDone, o_onFail)](#accountgrouplisto_ondone-o_onfail)  -- 管理者取得所有群組列表

[group.add(i_data, o_onDone, o_onFail)](#accountgroupaddi_data-o_ondone-o_onfail) -- 管理者新增群組

[group.delete(i_data, o_onDone, o_onFail)](#accountgroupdeletei_data-o_ondone-o_onfail) -- 管理者刪除群組

[group.listUsers(i_data, o_onDone, o_onFail)](#accountgrouplistusersi_data-o_ondone-o_onfail) -- 管理者取得群組內使用者

[group.listDevice(i_data, o_onDone, o_onFail)](#accountgrouplistdevicei_data-o_ondone-o_onfail) -- 管理者取得群組內設備

[group.addDevice(i_data, o_onDone, o_onFail)](#accountgroupadddevicei_data-o_ondone-o_onfail) -- 管理者新增群組設備

[group.deleteDevice(i_data, o_onDone, o_onFail)](#accountgroupdeletedevicei_data-o_ondone-o_onfail) -- 管理者刪除群組設備

[group.addUser(i_data, o_onDone, o_onFail)](#accountgroupadduseri_data-o_ondone-o_onfail) -- 管理者新增群組使用者

[group.deleteUser(i_data, o_onDone, o_onFail)](#accountgroupdeleteuseri_data-o_ondone-o_onfail) -- 管理者刪除群組使用者

[group.setBulkDevice(i_data, o_onDone, o_onFail)](#accountgroupsetbulkdevicei_data-o_ondone-o_onfail) -- 管理者重設群組設備

[group.setDevice(i_data, o_onDone, o_onFail)](#accountgroupsetdevicei_data-o_ondone-o_onfail) -- 管理者修改設備名稱

[user.login(i_data, i_connObj, o_onDone, o_onFail)](#accountuserlogini_data-i_connobj-o_ondone-o_onfail) -- 登入帳號

[user.logout(i_connObj, o_onDone, o_onFail)](#accountuserlogouti_connobj-o_ondone-o_onfail) -- 登出帳號

[user.setInfo(i_data, i_strAccount, o_onDone, o_onFail)](#accountusersetinfoi_data-i_straccount-o_ondone-o_onfail) -- 使用者設定帳號資訊

[user.getInfo(i_strAccount, o_onDone, o_onFail)](#accountusergetinfoi_straccount-o_ondone-o_onfail) -- 使用者取得帳號資訊

[user.setPassword(i_data, i_strAccount, o_onDone, o_onFail)](#accountusersetpasswordi_data-i_straccount-o_ondone-o_onfail) -- 修改密碼

[user.getPermission(i_strAccount, o_onDone, o_onFail)](#accountusergetpermissioni_straccount-o_ondone-o_onfail) -- 使用者查看帳號權限

[user.listGroup(i_data, i_strAccount, o_onDone, o_onFail)](#accountuserlistgroupi_data-i_straccount-o_ondone-o_onfail)  -- 使用者查看所在哪些群組

[user.getLogin(i_connObj, o_onDone, o_onFail)](#accountusergetlogini_connObj-o_ondone-o_onfail)  -- 取得是否登入中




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

  變數名稱: iReturn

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
            i_event.done("Account_admin_addUser", { 'iReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_addUser() 失敗! ");
            i_event.done("Account_admin_addUser", { 'iReturn': -100 });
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

  變數名稱: bReturn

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
            i_event.done("Account_admin_deleteUser", { 'bReturn': ii_data.bReturn });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_deleteUser() 失敗! ");
            i_event.done("Account_admin_deleteUser", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.admin.listUser (o_onDone, o_onFail);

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

  變數名稱: bReturn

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
            i_event.done("Account_admin_setUserPassword", { 'bReturn': ii_data.bReturn });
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

---
    i_data = 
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
    };
---

 + 傳出(output)

  變數名稱: bReturn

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
            i_event.done("Account_admin_setUserPermission", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_setUserPermission() 失敗! ");
            i_event.done("Account_admin_setUserPermission", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.admin.resetAdminPassword (o_onDone, o_onFail);

功能說明：管理者 - 忘記密碼

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: l_obj

  變數類型: Object

  變數說明: 
l_obj = {'strVersion': 版本號, 'strCustomerService': 客服電話};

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

  變數名稱: bReturn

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
            i_event.done("Account_admin_setAdminPassword", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_admin_setAdminPassword() 失敗! ");
            i_event.done("Account_admin_setAdminPassword", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.list(o_onDone, o_onFail);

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

  變數說明:
     l_data = 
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
            i_event.done("Account_group_add", { 'bReturn': ii_data });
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

  變數說明:
     l_data = 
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
            i_event.done("Account_group_delete", { 'bReturn': ii_data });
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

  變數說明:
     l_data = 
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

  變數說明:
     l_data = 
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

***---------------------------------------------------------------***

###Account.group.addDevice(i_data, o_onDone, o_onFail);

功能說明：群組內加入設備

變數說明：

 + 傳入(input)

  變數名稱: l_data

  變數類型: Object

  變數說明: 
        l_data = 
        {
            strGroupsName:群組名稱,
            strDevice:設備
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.addDevice(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_addDevice ii_data", ii_data);
            //回傳
            i_event.done("Account_group_addDevice", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_addDevice() 失敗! ");
            i_event.done("Account_group_addDevice", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.deleteDevice(i_data, o_onDone, o_onFail);

功能說明：群組內移除設備

變數說明：

 + 傳入(input)

  變數名稱: l_data 

  變數類型: Object

  變數說明:
        l_data = 
        {
            strGroupsName:群組名稱,
            strDevice:設備
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.deleteDevice(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_deleteDevice ii_data", ii_data);
            //回傳
            i_event.done("Account_group_deleteDevice", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_deleteDevice() 失敗! ");
            i_event.done("Account_group_deleteDevice", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.addUser(i_data, o_onDone, o_onFail);

功能說明：群組內加入帳號

變數說明：

 + 傳入(input)

  變數名稱: l_data 

  變數類型: Object

  變數說明:
     l_data = 
        {
            strGroupsName:群組名稱,
            strAccount:帳號
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.addUser(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_addUser ii_data", ii_data);
            //回傳
            i_event.done("Account_group_addUser", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_addUser() 失敗! ");
            i_event.done("Account_group_addUser", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.deleteUser(i_data, o_onDone, o_onFail);

功能說明：群組內移除帳號

變數說明：

 + 傳入(input)

  變數名稱: l_data

  變數類型: Object

  變數說明:
     l_data = 
        {
            strGroupsName:群組名稱,
            strAccount:帳號
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.deleteUser(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_deleteUser ii_data", ii_data);
            //回傳
            i_event.done("Account_group_deleteUser", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_deleteUser() 失敗! ");
            i_event.done("Account_group_deleteUser", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.setBulkDevice(i_data, o_onDone, o_onFail);

功能說明：群組內重設設備列表

變數說明：

 + 傳入(input)

  變數名稱: l_data

  變數類型: Object

  變數說明: 
    l_data = 
        {
            strGroupsName:群組名稱,
            strDeviceAr:設備表
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.setBulkDevice(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_setBulkDevice ii_data", ii_data);
            //回傳
            i_event.done("Account_group_setBulkDevice", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_setBulkDevice() 失敗! ");
            i_event.done("Account_group_setBulkDevice", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.group.setDevice(i_data, o_onDone, o_onFail);

功能說明：修改設備名稱

變數說明：

 + 傳入(input)

  變數名稱: l_data

  變數類型: Object

  變數說明: 
    l_data = 
        {
            strDevice:設備名稱,
            strNewDevice:新設備名稱
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.group.setDevice(l_data,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_group_setDevice ii_data", ii_data);
            //回傳
            i_event.done("Account_group_setDevice", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_group_setDevice() 失敗! ");
            i_event.done("Account_group_setDevice", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.user.login(i_data, i_connObj, o_onDone, o_onFail);

功能說明：帳號登入

變數說明：

 + 傳入(input)

  變數名稱: l_data 

  變數類型: Object

  變數說明:
     l_data = 
        {
            strAccount:帳號,
            strPassword:密碼
        }

 + 傳出(output)

  變數名稱: l_obj

  變數類型: Object

  變數說明: 

---
    l_obj =
    {
        'iReturn': 事件編號,(-99忘記密碼 1正常登入)
        'strAccount': 使用者帳號,
        'iLoginCount': 登入次數,
        'strLoginTime': 登入時間,
        'objPermissions': 權限(物件)
    };
---

 + 回傳(return)

  無

 + 範例:
---
    Account.user.login(l_data, i_event.conn,
        function (ii_data)
        {
            if (ii_data.bForget != undefined)
            {
                log.Json("handlerPermissions::Account_user_login 忘記密碼 ii_data", ii_data);
                //回傳
                i_event.done("ForgetPass", { 'bForget': true });
            }
            else
            {
                log.Json("handlerPermissions::Account_user_login ii_data", ii_data);
                //回傳
                i_event.done("Account_user_login", { 'objLogin': ii_data });
            }
        },
        function ()
        {
            log.Error("handlerPermissions::LoginAccount() 失敗! ");
            i_event.done("Account_user_login", { 'objLogin': null });
        });
---

***---------------------------------------------------------------***

###Account.user.logout(i_connObj, o_onDone, o_onFail);

功能說明：帳號登出

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.user.logout(i_event.conn,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_user_logout ii_data", ii_data);
            //回傳
            i_event.done("Account_user_logout", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_user_logout() 失敗! ");
            i_event.done("Account_user_logout", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.user.setInfo(i_data, i_strAccount, o_onDone, o_onFail);

功能說明：設定帳號資訊

變數說明：

 + 傳入(input)

  變數名稱: i_data

  變數類型: Object

  變數說明: 

---
    i_data= 
        {
            'strEmail':       //電子信箱
            'bEmailNotify':   //信箱通知勾選
            'strPhone':       //電話資料
            'bSMSNotify':     //簡訊通知勾選
            'strUserName':    //使用者名稱
            'strLanguages':   //語系控制
            'bSystemAegis':   //系統保護
        };
---

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.user.setInfo(l_data, l_user.strAccount,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_user_setInfo ii_data", ii_data);
            //回傳
            i_event.done("Account_user_setInfo", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_user_setInfo() 失敗! ");
            i_event.done("Account_user_setInfo", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.user.getInfo(i_strAccount, o_onDone, o_onFail);

功能說明：取得帳號資訊

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: Object

  變數說明:

---     
    var l_obj = {
            'strEmail':     //電子信箱
            'bEmailNotify': //信箱通知勾選
            'strPhone':     //電話資料
            'bSMSNotify':   //簡訊通知勾選
            'strUserName':  //使用者名稱
            'strLanguages': //語系控制
            'bSystemAegis': //系統保護
    };
---

 + 回傳(return)

  無

 + 範例:
---
    Account.user.getInfo(l_user.strAccount,
        function (ii_data)
        {
        },
        function ()
        {
        });
---

***---------------------------------------------------------------***

###Account.user.setPassword(i_data, i_strAccount, o_onDone, o_onFail);

功能說明：修改密碼

變數說明：

 + 傳入(input)

  變數名稱: l_data 
  變數類型: Object
  變數說明: 
    l_data = 
        {
            'strOldPassword':   //原本的密碼
            'strNewPassword':   //新的密碼
        }

 + 傳出(output)

  變數名稱: 沒有定義

  變數類型: bool

  變數說明: 是否成功

 + 回傳(return)

  無

 + 範例:
---
    Account.user.setPassword(l_data, l_user.strAccount,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_user_setPassword ii_data", ii_data);
            //回傳
            i_event.done("Account_user_setPassword", { 'bReturn': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_user_setPassword() 失敗! ");
            i_event.done("Account_user_setPassword", { 'bReturn': false });
        });
---

***---------------------------------------------------------------***

###Account.user.getPermission(i_strAccount, o_onDone, o_onFail);

功能說明：查看帳號權限

變數說明：

 + 傳入(input)

  無

 + 傳出(output)

  變數名稱: l_obj定義

  變數類型: Object

  變數說明:

---
    l_obj = 
    {
        'bVideo': 控制錄影權限
        'bPlayback': 操作回放權限
        'bMoveScale': 設備位移縮放
        'bAdjustment': 影像調整權限
        'bSoundOutput': 聲音輸出
        'bSetDate': 設定日期時間
        'bSetDeviceName': 設定設備名稱
        'bSetFPS': 設定FPS
        'bSetSubtitle': 設定字幕打印
        'bAlertEvent': 警報事件處理
        'bBackup': 下載備份權限
        'bPhotograph': 拍照畫面權限
        'bUpdate': 軟體更新權限
        'bLogin': 登入權限
    };
---

 + 回傳(return)

  無

 + 範例:
---
    Account.user.getPermission(l_user.strAccount,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_user_getPermission ii_data", ii_data);
            //回傳
            i_event.done("Account_user_getPermission", { 'objPermissions': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_user_getPermission() 失敗! ");
            i_event.done("Account_user_getPermission", { 'objPermissions': null });
        });
---

***---------------------------------------------------------------***

###Account.user.listGroup(i_data, i_strAccount, o_onDone, o_onFail);

功能說明：查看群組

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
    Account.user.listGroup(l_data, l_user.strAccount,
        function (ii_data)
        {
            log.Json("handlerPermissions::Account_user_listGroup ii_data", ii_data);
            //回傳
            i_event.done("Account_user_listGroup", { 'strGroupsAr': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::Account_user_listGroup() 失敗! ");
            i_event.done("Account_user_listGroup", { 'strGroupsAr': null });
        });
---