# IC.Notify.register(level, methods, account, cb)
* Description: Register notification methods to an event level of an account or all accounts.

***

## Parameters

1. ***level***
  * Type: `String`
  * Description: Name of an event level.

2. ***methods***
  * Type: `Array of String`
  * Description: Names of notification methods which will be registered to corresponding `account` and `level`.

1. ***account*** **(optional)**
  * Type: `String`
  * Description: Account name. If it is not given, register `methods` to `level` of all accounts.

4. ***cb***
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
IC.Notify.register("red", ["SMS", "email", "client", "Hello"], "kent", cb);
```