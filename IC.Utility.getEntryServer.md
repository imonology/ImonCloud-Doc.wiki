
###IC.Utility.getEntryServer (secured);

功能說明
------------

功能說明功能說明功能說明功能說明功能說明功能說明功能說明功能說明

getEntryServer = function (secured) {

	return (secured ? 'https' : 'http') URL ; 
}


變數說明
---------------
+ 傳入(input)
    
    + secured

      變數類型:  Boolean

      變數說明: 是否為 安全連結。


+ 傳出(callback)

       無

+ 回傳(return)
    
	 + return  (secured ? 'https' : 'http') URL ; 

        變數類型:  string 

        變數說明:  secured = ture 回傳 HTTPS 。 secured = false 回傳 HTTP 。 
	
	
