![Alert Setup](https://github.com/InitialState/beerfridge/wiki/img/BeerAlerts.jpg)

Let's create a SMS alert whenever inventory gets low inside of our fridge.  

We are going to follow the Trigger notification setup process outlined on [the support page](https://support.initialstate.com/hc/en-us/articles/360002992031-Adding-a-Trigger?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Beer%20Fridge%20-%20%5BFUS%5D%20-%20Adding%20a%20Trigger%20Support%20Page). 

1. Make sure your beer data bucket is loaded.
2. Click on the bucket's settings in the data shelf (under its name).
3. Click on the Triggers tab.
4. Select the data stream to trigger on (you can use the drop-down list to select from existing streams once a data bucket has loaded or you can type in the stream name/key manually; *note Safari does not support HTML5 dropdown lists). In my example screenshot above, I selected :beer: Bottles Present.
5. Select the conditional operator, in this case '<'.
6. Select the Trigger value that will trigger an action (manually type in the desired value). In my example, I typed in 6. Whenever my fridge detects less than 6 beers present, I will get a notification.
7. Click the '+' button to add the Trigger condition.
8. Select the action (current actions available are notify by SMS or email).
9. Click the '+' button to add the action.
10. Input any verification code if adding a new phone number or email to complete setup.

Your trigger is now live and will fire when the condition is met. Click done to return to the main screen.

![PIR SMS](https://github.com/InitialState/beerfridge/wiki/img/BeerSMS.png)

Whenever the number of beers present is less than the threshold you set, you will get a text message. You can set alerts on anything in your beer fridge dashboard such as "Temperature(F) < 41" if your fridge gets too hot or anytime ":door: Door = Open". 

_*Note: for all triggers, the actual emoji token is used for both the input stream and the condition.  For example:_
```
:beer: Bottles Present
```

[<< Part 4: Your Personal Dashboard](Part-4.-Your-Personal-Dashboard)