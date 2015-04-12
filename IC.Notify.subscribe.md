# IC.Notify.subscribe(account, connection, cb)
* Description: 

***

## Parameters

1. ***account***
  * Type: `String`
  * Description: Account name.

2. ***connection***
  * Type: `Object`
  * Description: Web socket connection object.

3. ***cb***
  * Type: `Function`
  * Description: CallBack function.
    * Parameters
      1. ***err***
         * Type: `Error Object`
         * Description:

## Return Value
* None

## Example
```
var cb = function (err) {
	if (err) {
		console.log(err.toString());
	}
};
IC.Notify.subscribe("kent", event.conn, cb);
```