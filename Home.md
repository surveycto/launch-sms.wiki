# The launch-sms field plug-in
he **launch-sms** field plug-in can launch the Android SMS application, populating it with a phone number and message captured in the form, ready to be sent by the user.

![launch-sms screenshot](https://github.com/surveycto/launch-sms/blob/master/extras/launch-sms.jpg)

This SMS might contain important feedback for the respondent that was captured in the form. For example, the SMS could contain the details of an assessment, an appointment to be kept, or a receipt for a transaction. There are numerous potentially useful applications for generating SMS messages.

Please note that this field plug-in works only on Android.

## Getting started

First, [download the field plug-in zip file](https://github.com/surveycto/launch-sms/raw/master/launch-sms.fieldplugin.zip) from the GitHub repository. A [sample form](https://github.com/surveycto/launch-sms/blob/master/extras/test-form/Launch%20SMS.xlsx) in Excel format is also available for quick testing.

Secondly, you will have to attach the field plug-in zip file to your form, and the name of the plug-in must be specified in a field's _appearance_ parameter, with the prefix "custom-". 

Thirdly, the **launch-sms** field plug-in also requires two parameters to be specified:

1. `number`: The phone number to send the message to. 
2. `message`: The message to send to the specified number.

Both of the above parameters can be dynamically be populated with values entered into fields in the form design. The [product documentation](https://docs.surveycto.com/02-designing-forms/03-advanced-topics/06.using-field-plug-ins.html) has specific instructions but in the end, your plug-in should be something like the following:

```
custom-launch-sms(number=${number},message=${message})
```

In the above example, the phone number is specified as the value stored in the "number" field in the form design, and the message to be sent is specified as the value stored in the "message" field.

## Using the field plug-in on a device

For the user of your form, using the **launch-sms** field plug-in is as simple to use as filling out a phone number, a message to send, and tapping on the "SEND SMS" button.

**Please note:** the plug-in can't tell valid phone numbers apart from non-phone numbers. You will have to design your form to help validate phone numbers. Similarly, limits on the length of SMS messages imposed by cellular providers aren't accounted for. However, the user of your form could return to SurveyCTO Collect, fix any problems with the phone number and tap on "SEND SMS" again.

## Example use case
In addition to the basic sample form you see on GitHub, see [this sample form](https://docs.google.com/spreadsheets/d/1FexYQAJDV5jDiV8jEGtyHuyo6H7JFmPL7N6WmW1Z6MM/edit?usp=sharing) for an example use case. In this sample form, farmers are interviewed, and qualifying farmers will be sent an SMS inviting them to a cooperative meeting. Take a look!

Other examples include:
* SMSing a consent statement to a research participant.
* Sending an SMS to a survey respondent's phone to help confirm the supplied number is correct.
* A simple solution for notifying survey supervisors of some event in an interview.

## Additional notes
While the field plug-in itself is useful, the **launch-sms** field plug-in is also an example for developers on how to use [Android intents](https://support.surveycto.com/hc/en-us/articles/360033693033-Using-Android-intents) as part of a field plug-in, to launch and send data to another Android application (this is why **launch-sms** works only on Android). While this was possible before, you can now design intuitive interfaces which help the users of your form understand intuitively what to do.
