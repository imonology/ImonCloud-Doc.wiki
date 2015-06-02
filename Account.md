Account.admin.addUser(i_data, o_onDone, o_onFail)

功能說明：創造使用者帳號

變數說明：

傳入(input)
變數名稱: i_data
變數類型: object
變數說明: 
i_data = {
strAccount:帳號,
strPassword:密碼
};

傳出(output)
變數名稱: iRetun	是否成功
變數類型:
變數說明:

回傳(return)
無

範例:
    Account.admin.addUser(l_data,
        function (ii_data)
        {
            //log.Json("handlerPermissions::RegisterAccount ii_data", ii_data);
            //回傳
            i_event.done("Account_admin_addUser", { 'iRetun': ii_data });
        },
        function ()
        {
            log.Error("handlerPermissions::RegisterAccount() 失敗! ");
            i_event.done("Account_admin_addUser", { 'iRetun': -100 });
        });


---------------------------------------------------------------