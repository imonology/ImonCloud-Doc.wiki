
###IC.Utility.whichPartition(arg);


功能說明
------------

arg = path array


whichPartition = function (arg) {

	for (var i in arg) {

		if (typeof(arg[i]) === "string")

		paths = paths + arg[i] + " ";

	}


				return partitions;


}


變數說明
---------------
+ 傳入(input)
    
    + arg

      變數類型:  Array

      變數說明: Path Array

+ 傳出(callback)

    無

+ 回傳(return)
    
	 + return partitions; 

        變數類型:  array

        變數說明: partitions 。
	
	