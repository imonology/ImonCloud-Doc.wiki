
###IC.Utility.findFiles(arg);

arg[path,onDone,sortOption,rexmatch , ctime{start,end} , mtime{start,end},reverse ,limit,outputFilenameOnly]

arg.onDone(errMsg);

arg.onDone(FileList);


功能說明
------------

開啟檔案清單 


findFiles = function (arg) {

	switch ( arg.sortOption ) {

					case 'filenameLocale':

						return a.file.localeCompare(b.file);

						break;

					case 'filename':

						return a.file - b.file; // length of filename

						break;

					case 'lengthOfFilename':

						return a.file.length - b.file.length; // length of filename

						break;

					case 'atime':

						return a.stat.atime - b.stat.atime; // access time of file

						break;

					case 'mtime':

						if (!a.stat) return 0;

						if (!b.stat) return 0;

						if (!a.stat.mtime) return 0;

						if (!b.stat.mtime) return 0;

						return a.stat.mtime - b.stat.mtime; // modification time of file

						break;

					case 'ctime':

						return a.stat.ctime - b.stat.ctime; // creation time of file

						break;

					case 'filesize':

						return a.stat.size - b.stat.size; // size of file

						break;

					default:
					break;

				}
	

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
