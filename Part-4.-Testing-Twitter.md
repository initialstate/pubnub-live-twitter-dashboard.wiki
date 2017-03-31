<p align="center">
<img width="60%" src="https://cloud.githubusercontent.com/assets/10930201/23808439/7d5a2d32-058f-11e7-91c8-3924fa97a5c4.png"></p>

Twitter does have [their own API](https://dev.twitter.com/rest/public), but PubNub has made consuming it easy by providing us with a public subscription key. As I noted in Part 2, PubNub's Twitter stream only pulls in 50 messages a second, but we're throttling the number of messages sent to IBM Watson's sentiment analysis to just 1,000/day anyways. If you're interested in sifting through all of the tweets every second because you have a less popular keyword, or if you're paying for IBM's services, checkout the last section: [**BONUS - Part 7**: The Ultimate Stream](BONUS-Part-7.-The-Ultimate-Stream)


I initially wrote this project in Python because that's the language I'm most familiar in, but I've gone ahead and added JavaScript versions of all the scripts too! These could easily be adapted into another language thanks to PubNub's many SDKs.

# Python
To use PubNub on your own machine (or perhaps a Raspberry Pi?), you need to install it using the command line:
```
pip install 'pubnub>=4.0.8'
```
You can see other installation methods [here](https://www.pubnub.com/docs/python/pubnub-python-sdk).

> Note: You may need to place "sudo" before the command if you receive a permissions error.

To see if the Twitter feed will work, just run the [twitterTest.py](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/twitterTest.py) script! You can copy it to your computer by saving it to a folder you usually run code from or by creating a file with ```nano twitterTest.py``` and pasting it.

Run the script:
```
python twitterTest.py
```

Give it a second or two to actually find a tweet that matches our criteria on line 32 (['Trump','trump','POTUS','potus']), and you should start seeing messages print out:
```
@grassosteve @POTUS big time, which will lead to the other
Here we go Trump care conservative Republicans are not happy but from past told them to shut up and vote the way he tells them to so funny
#NativeNationsRise #yourlastterm @realDonaldTrump https://t.co/o2a4d7g3wT
45 says we should “invest in women’s health,” but has only nominated anti-choice #SCOTUS . #StopGorsuch #TrumpLies #TheResistance
```

If that works, we can move on to the master script!

# JavaScript
To use PubNub on your own machine (or perhaps a Raspberry Pi?), you need to install it using the command line:
```
npm install pubnub
```
You can see other installation methods [here](https://www.pubnub.com/docs/python/pubnub-python-sdk).

> Note: You may need to place "sudo" before the command if you receive a permissions error.

To see if the Twitter feed will work, just run the [twitterTest.js](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/twitterTest.js) script! You can copy it to your computer by saving it to a folder you usually run code from or by creating a file with ```nano twitterTest.js``` and pasting it.

Run the script:
```
node twitterTest.js
```

Give it a second or two to actually find a tweet that matches our criteria on line 16 (Trump, trump, or any capitalization of POTUS), and you should start seeing messages print out:
```
@grassosteve @POTUS big time, which will lead to the other
Here we go Trump care conservative Republicans are not happy but from past told them to shut up and vote the way he tells them to so funny
#NativeNationsRise #yourlastterm @realDonaldTrump https://t.co/o2a4d7g3wT
45 says we should “invest in women’s health,” but has only nominated anti-choice #SCOTUS . #StopGorsuch #TrumpLies #TheResistance
```

If that works, we can move on to the master script!


[<< Part 4: Putting it All Together](Part-4.-Putting-it-All-Together) - [Part 4: The Code >>](Part-4.-The-Code)