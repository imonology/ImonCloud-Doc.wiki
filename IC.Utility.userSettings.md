
###IC.Utility.userSettings(section,name);


功能說明
------------

獲得  g_settings[section]; 

獲得 g_settings[section][name];


userSettings = function (section, name) {

    return g_settings[section];

    return g_settings[section][name] ;

	return undefined;


}


變數說明
---------------
+ 傳入(input)
    
    + section 

      變數類型:  String

      變數說明: section 

    + name

      變數類型:  String

      變數說明: name


+ 傳出(callback)

   無


+ 回傳(return)
    
    + return g_settings[section] ; 

        變數類型:  string 

        變數說明: 回傳 g_settings[section]。

    + return g_settings[section][name] ; 

        變數類型:  string 

        變數說明: 回傳 g_settings[section][name]。


    + return undefined; 

        變數類型:  undefined

        變數說明: 空資料，回傳 undefined 。

