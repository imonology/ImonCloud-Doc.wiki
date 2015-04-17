* [sendSMS(dst_num,text,onDone,media_urls,sp)](#icnotifysendsmsdst_numtextondonemedia_urlssp)
  * Description: Send an SMS message to a phone number or phone numbers.

* [customizeMethod(name,cb)](#icnotifycustomizemethodnamecb)
  * Description: Add a customized notification method.

* [register(level,methods,account,cb)](#icnotifyregisterlevelmethodsaccountcb)
  * Description: Add an event level with notification methods to an account or all accounts. There are three built-in notification methods: `SMS`, `email`, `client`.

* [subscribe(account,connection,cb)](#icnotifysubscribeaccountconnectioncb)
  * Description: Subscribe account's notification levels which have `client` method for sending online web notifications to it.

* [alert(name,info,level,cb)](#icnotifyalertnameinfolevelcb)
  * Description: Issue information to accounts who would like to receive notifications when an event occurred with specific level.

***---------------------------------------------------***

# IC.Notify.sendSMS(dst_num,text,onDone,media_urls,sp)
* Description: Send an SMS message to a phone number or phone numbers.

***

## Parameters

1. ***dst_num***
  * Type: `String` or `Array of String`
  * Description: Phone number the message send to. A phone number must start with a `+` and be followed by digits,for example `+886912345678`.

2. ***text***
  * Type: `String`
  * Description: Content of a message.

3. ***onDone***
  * Type: `Function`
  * Description: CallBack function.
    * Parameters
      1. ***err***
         * Type: `Error Object`
         * Description:
      2. ***MIR***
         * Type: `Object`
         * Description: [Message Instance Resource](https://www.twilio.com/docs/api/rest/message#instance)

4. *media_urls* **(optional)**
  * Type:
  * Description: Not yet test.

5. *sp* **(optional)**
  * Type:
  * Description: Service provider. Not yet implement.

## Return Value
* None

## Example
```
var onDone = function (err, MIR) {
	if (err) {
		console.log(err.toString());
	}
	else {
		console.log(MIR);
	}
};
IC.Notify.sendSMS("+886912345678", "Hello World!", onDone);
```

***---------------------------------------------------***

# IC.Notify.customizeMethod(name,cb)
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
* `true` if type of `cb` is a `Function`, otherwise `false`.

## Example
```
var cb = function(info, user) {
	console.log("Hello " + user.account);
	console.log(info);
};
IC.Notify.customizeMethod("Hello", cb);
```

***---------------------------------------------------***

# IC.Notify.register(level,methods,account,cb)
* Description: Add an event level with notification methods to an account or all accounts. There are three built-in notification methods: `SMS`, `email`, `client`.

***

## Parameters

1. ***level***
  * Type: `String`
  * Description: Name of an event level.

2. ***methods***
  * Type: `Array of String`
  * Description: Names of notification methods which will be registered to corresponding `account` and `level`.

3. ***account*** **(optional)**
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

***---------------------------------------------------***

# IC.Notify.subscribe(account,connection,cb)
* Description: Subscribe account's notification levels which have `client` method for sending online web notifications to it.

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

***---------------------------------------------------***

# IC.Notify.alert(name,info,level,cb)
* Description: Issue information to accounts who would like to receive notifications when an event occurred with specific level.

***

## Parameters

1. ***name***
  * Type: `String`
  * Description: Event name.

2. ***info***
  * Type: `Object`
  * Description: Object providing event information. In current version, `info` must have a `String` type property `msg` as an event description.

3. ***level***
  * Type: `String`
  * Description: Event level.

4. ***cb***
  * Type: `Function`
  * Description: CallBack function.
    * Parameters
      1. ***errs***
        * Type: `Array of Error Object`
        * Description:

## Return Value
* None

## Example
```
var info = {msg: "This is a test."};
var cb = function (err) {
	if (err) {
		console.log(err.toString());
	}
};
IC.Notify.subscribe("Hello World!", info, "black", cb);
```

***---------------------------------------------------***