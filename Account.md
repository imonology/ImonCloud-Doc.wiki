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