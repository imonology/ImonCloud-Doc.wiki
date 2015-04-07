
###IC.Utility.getDateTimeJson(date);

功能說明
------------

Date 轉 JSON 格式 


getDateTimeJson = function (date) {

	var timeObj =  {

"year" : parseInt(year), 

			"month": parseInt(month), 

			"monthday":  parseInt(day),  

                        "weekday": date.getDay(), 

			"hour": parseInt(hour), 

			"minute": parseInt(min), 

			"second": parseInt(sec)

        timeObj.weekDay = 'sunday';

};

    return timeObj;


}


變數說明
---------------
+ 傳入(input)
    
    + date

      變數類型:  DATE

      變數說明: DATE 資料格式

+ 傳出(callback)

    無

+ 回傳(return)
    	
	 + return timeObj; 

        變數類型:  JSON OBJECT

        變數說明: JSON格式 的 DATE 資料。