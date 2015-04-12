# IC.Notify.customizeMethod(name, cb)
* Description: Add a customized notification method.

***

## Parameters

1. ***name***
  * Type: `String`
  * Description: Name of customized method.

2. ***cb***
  * Type: `Function`
  * Description: Definition of customized method.
    * Parameters
      1. ***info***
         * Type: `Object`
         * Description: Event information.
      2. ***user***
         * Type: `Object`
         * Description: User data.

## Return Value
* None

## Example
```
var cb = function(info, user) {
	console.log("Hello " + user.account);
	console.log(info);
};
IC.Notify.customizeMethod("Hello", cb);
```