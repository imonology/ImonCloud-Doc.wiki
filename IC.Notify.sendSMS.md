# IC.Notify.sendSMS(dst_num, text, onDone, media_urls, sp)
* Description: Send an SMS message to a phone number or phone numbers.

***

## Parameters

1. ***dst_num***
  * Type: `String` or `Array of String`
  * Description: Phone number the message send to. A phone number must start with a `+` and be followed by digits, for example `+886912345678`.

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