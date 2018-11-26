<img width="150" src="https://www.initialstate.com/images/initialstate-stack-medium.png" align="left">


We want to stream all of our sensor data to a cloud service and have that service turn our data into a nice interactive dashboard that updates in real-time. 

We are going to use [Initial State](https://www.initialstate.com/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BSU%5D%20-%20Initial%20State%20webpage).

# Getting Started
Go to [https://api.init.st/auth/#/register/](https://api.init.st/auth/#/register/?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BSU%5D%20-%20Sign%20up) and create a new account.

# Get Your Access Key

Association with your Initial State account happens because of the Access Key parameter. If you go to your Initial State account in your web browser, click on your username in the top right, then go to “my account”, you will find your access key at the bottom of the page under “Streaming Access Keys”. It's the long series of letters and numbers.

![Access Keys](https://github.com/InitialState/beerfridge/wiki/img/access-keys.png)

Every time you create a data stream, that access key will direct that data stream to your account (so don’t share your key with anyone).

**Copy-paste this key into line 27 of the Initial State block in PubNub.**

# Test the Streamer

Go to the Initial State block inside of your PubNub app. Make sure that the block is **Running** and that you added your access key to the code.

Copy-paste the following into the "Test Payload" box:
```
{
     "events": [
         {
             "key": "temperature",
             "value": 16
         }
     ],
     "bucketKey": "pubnubTest"
}
```

Click "Publish". If you see the following message in the debug console, then you successfully published to Initial State! 

<img width="100%" alt="screen shot 2017-03-09 at 1 18 36 pm" src="https://cloud.githubusercontent.com/assets/10930201/23766594/25c35d74-04cb-11e7-938e-019452c70311.png">

Now let's go check out our message in a dashboard.

# Profit

Go back to your Initial State account in your web browser. We only sent our bucket key, so we need to manually create a bucket using the bucket shelf.

<img width="40%" alt="screen shot 2017-03-09 at 3 11 21 pm" src="https://cloud.githubusercontent.com/assets/10930201/23770924/b0a243f6-04da-11e7-913d-76136031cc6c.png" align="left">

At the top of your bucket shelf, click the +cloud icon to create a new streaming bucket. Name your bucket and check the "Configure Endpoint Keys" box to specify the bucket key. 

**This must match the key you just sent through PubNub so enter "pubnubTest".** 

Click the "Create" button at the bottom and the new bucket should be listed at the top of your shelf.

<img width="15%" alt="screen shot 2016-01-22 at 10 58 52 am" src="https://cloud.githubusercontent.com/assets/10930201/23770999/f28f1a5a-04da-11e7-89ab-eca8c3e78b40.png" align="right">

Click on this bucket and you'll see a tile that says "temperature" with a value of 16!

Time to get everything working together.

[<< Part 2: IBM Bluemix Setup](Part-2.-IBM-Bluemix-Setup) - [Part 4: Putting it All Together >>](Part-4.-Putting-it-All-Together)