
###IC.Utility.findFiles(arg);

arg[path,onDone,sortOption,rexmatch , ctime{start,end} , mtime{start,end},reverse ,limit,outputFilenameOnly]

arg.onDone(errMsg);

arg.onDone(FileList);


功能說明
------------

開啟檔案清單 


findFiles = function (arg) {


}


變數說明
---------------
+ 傳入(input)
    
    + arg

      變數類型:  Data Object 

      變數說明: 
{

path

,onDone

,sortOption

,rexmatch 

, ctime{start,end} 

, mtime{start,end}

,reverse

 ,limit

,outputFilenameOnly

}





+ 傳出(callback)

   + arg.onDone(errMsg);

      變數類型:  callback function 

      變數說明: onDone = function(errMsg)

         + errMsg 

            變數類型:  string

            變數說明: 網頁傳送錯誤訊息

     
   + arg.onDone(FileList);

      變數類型:  callback function 

      變數說明: onDone = function(FileList)

         + FileList 

            變數類型:  Array 

            變數說明: File Data

+ 回傳(return)
	
    無
