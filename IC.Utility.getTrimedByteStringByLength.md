
###IC.Utility.getTrimedByteStringByLength(pString, trimedByteSz) ;

功能說明
------------

獲得  ByteString  ，可設定獲得文字長度。


getTrimedByteStringByLength = function (pString, trimedByteSz) {

	return  ByteStringByLength;

}


變數說明
---------------
+ 傳入(input)

    + pString; 

        變數類型:  ByteString

        變數說明: 需要處理的 ByteString 

    + trimedByteSz; 

        變數類型:  int

        變數說明: 設定長度

+ 傳出(callback)

    無

+ 回傳(return)

    + return ByteStringByLength; 

        變數類型:  String

        變數說明: 回傳設定長度的ByteString