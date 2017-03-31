# Python

The final script is called [pubnubStream.py](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/pubnubStream.py).

The most important thing you need to do before you try to run this script is **add your PubNub keys**:
* Lines 17 and 18: These keys can be found inside of the PubNub App you created in Part 1. Click on the "Key Info" tab and then on the "Free" key block to copy-paste them.

## A Brief Overview of the Code

Lines 1-5 import all of our modules.

Lines 7-20 are where we configure PubNub with both the public Twitter key and the private keys associated with our account.

Lines 23-33 handle the results of any publish call and will tell us if a publish was successful.

Lines 36-71 handle the subscription to the Twitter stream. If you want to change what keywords are looked for, you can do so on line 40 ('Donald' was omitted because I kept picking up tweets about McDonald's). Starting at line 64, we actually handle the tweets - first searching for any of the keywords and then publishing the message to our sentiment-analysis channel (which is associated with the IBM Watson block).

Lines 74-134 handle the subscription to the sentiment analysis output. On line 78 we specify our Initial State bucket key ("pubnubtrump"). We will need this to create our bucket in Initial State! Lines 99-134 handle the sentiment analysis response. We build the payload to send to our Initial State block here (using the merge function on lines 137-145) and then publish it.

Lines 149-155 are where we configure our PubNub channel subscriptions and tell them which callback class to use.

> Note: On line 67 we are sleeping for 90 seconds before publishing to our sentiment analysis block. This line is present because the free tier for IBM Bluemix appears to cap users at 1,000 calls a day. Only sending every minute and a half ensures that we never reach that cap. If you want near-real-time action, just remove the sleep.

## Run the Script

Run the script with 
```
python pubnubStream.py
```

You should see the payload start printing out and output in your PubNub block debug console!

Time to check the tweets out in a dashboard.

[<< Part 4: Testing Twitter](Part-4.-Testing-Twitter) - [Part 5: Your Personal Dashboard >>](Part-5.-Your-Personal-Dashboard)

