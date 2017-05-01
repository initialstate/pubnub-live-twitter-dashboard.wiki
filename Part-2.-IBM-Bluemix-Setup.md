![logo-bluemix](https://cloud.githubusercontent.com/assets/10930201/23725410/0b6c2876-0416-11e7-8ef0-9cedd1319297.png)

IBM Bluemix provides us access to the Watson APIs - most importantly, the sentiment analysis. You can use it for free for 30 days, too!

# Getting Started

All good services start with a sign-up, so register at this link: [https://console.ng.bluemix.net/registration/](https://console.ng.bluemix.net/registration/)

After a successful registration, you'll have to confirm your account via email. Once back on the main page, navigate to *Products & Services* -> *Launch Bluemix*.

You'll be prompted to name your "organization" and "space" - I just named mine "Twitter Stream" and "dev".

# Get Your API Key

Next we need to provision the AlchemyAPI. Click on "Apps" or "Catalog" and either search for "AlchemyAPI" or look under *Services* -> *Watson*.

Clicking on the AlchemyAPI service will take you to a page describing it that also allows you to change the service and credentials names. If you scroll down you can see the pricing plans - "Free" should already be selected.

Click "Create" to add the service!

You should be taking to a new service page. Click on the "Service Credentials" tab - you should see one set of credentials already created for you.

Select the "View Credentials" drop-down to see your "apiKey". **Copy-paste this key to line 13 in your IBM Watson PubNub block.**

> Note: IBM Bluemix just announced the [retirement of the AlchemyAPI service](https://www.ibm.com/blogs/bluemix/2017/03/bye-bye-alchemyapi/). They say to use instead the Natural Language Understanding service, also under Watson. Follow the same steps above but choose the Natural Language Understanding service instead. **Use the [IBMWatsonUpdated.js](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/IBMWatsonUpdated.js) script for your IBM block if using the Natural Language Understanding service. _Don't forget to add your credentials to the block code_**

# Test the Streamer

Go to the IBM Sentiment Analysis block inside of your PubNub app. Make sure that the block is **Running** and that you added your API key to the code.

Copy-paste the following into the "Test Payload" box:
```
{
    "session_id": 1,
    "text": "I am happy!"
}
```

Click "Publish". If you see the following message in the debug console, then you successfully published to Watson and receive a sentiment score! 

<img width="100%" alt="screen shot 2017-03-10 at 11 06 26 am" src="https://cloud.githubusercontent.com/assets/10930201/23804967/a73b614c-0581-11e7-83f8-0ea757e31857.png">

Now to get our Initial State access key!

[<< Part 1: PubNub Setup](Part-1.-PubNub-Setup) - [Part 3: Initial State >>](Part-3.-Initial-State)