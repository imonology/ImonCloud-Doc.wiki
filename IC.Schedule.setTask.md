
### IC.Schedule.setTask({id: , callback: , monthday: , weekday: , hour:, minute:, cycle: argument:, action: , suspend: , descritpion: , onDone: });


功能說明
------------

新增一項排程工作/或設定一項已經存在的排程工作。


變數說明
---------------
+ 傳入(input)
    
    + {id: , callback: , monthday: , weekday: , hour:, minute:, cycle: argument:, action: , suspend: , descritpion: , onDone: }

      變數類型:  Object

      變數說明: 資料

* id: task ID
If

* callback:
When condition matching, the callback will be executed.

* monthday: 
1 to 31

* weekday:
Monday, Tuesday, Wednesday, Thursday, Friday, and Sunday

* hour:
0 to 23

* minute:
0 to 59

* cycle:
supported: hourly, daily, weekly, monthly

* argument: 
The argument will be the input for callback function 

* action:
The action should be the callback name which is expected to execute. 

* suspend:
Without delete, this task will not be executed when condition is matched.

* description:
You can give some descriptions for this task.

+ 傳出(callback)
	
    onDone

{scheduleId: , message: }

+ 回傳(return)
    
	無






