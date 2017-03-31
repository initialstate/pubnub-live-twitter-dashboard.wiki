If you're looking to sift through every single tweet that's coming in you'll need to consume the Twitter API directly. You can do this using the [pubnubStreamUnlimited.py script](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/pubnubStreamUnlimited.py) or the [pubnubStreamUnlimited.js script](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/pubnubStreamUnlimited.js).

If you're planning on analyzing more than 1000 tweets a day, you'll also have to upgrade your IBM Bluemix plan. The current AlchemyAPI plan looks like this:
<p align="center"><img width="50%" src="https://cloud.githubusercontent.com/assets/10930201/24256083/3b867ed0-0fb5-11e7-90c2-5bfb41a0fc4d.png"></p>

As I mentioned earlier, [IBM will soon be switching sentiment analysis over from the AlchemyAPI to Natural Language Understanding](https://www.ibm.com/blogs/bluemix/2017/03/bye-bye-alchemyapi/). The pricing structure is slightly different:
<p align="center"><img width="50%" src="https://cloud.githubusercontent.com/assets/10930201/24256250/a709a18c-0fb5-11e7-8582-4cc1ccd1e418.png"></p>

Once you've figured out if you need to upgrade your IBM Bluemix service or not, you can get started using the Twitter API!

# Get Twitter API Credentials

To get your Twitter API Credentials you will need to:
1. [Create a Twitter developer account](https://dev.twitter.com/)
2. [Create an application](https://apps.twitter.com/app/new)
3. Click on your app to be taken to its Details page. Click on the "Keys and Access Tokens" tab at the top to find and copy your **Consumer Key**, **Consumer Secret**, **Access Token**, and **Access Token Secret** (you may need to generate the access tokens).

**Copy-paste these keys into their respective spots on lines 11-14 in the Python script or lines 7-10 in the Node script.** 

# Install a Twitter Module

## Python
[Tweepy](http://tweepy.readthedocs.io/en/v3.5.0/index.html) is an awesome library for accessing the Twitter API through Python. To install it run:
```
pip install tweepy
```

## Node
You can install [Twitter for Node.js](https://github.com/desmondmorris/node-twitter/) with:
```
npm install twitter
```

> Note: If you receive a permissions error, add "sudo" to the front of the command

# Don't Forget

Add your PubNub subscribe and publish keys to this script too!

Now you should be all set to ingest the flood of data! I must say that I was super impressed watching PubNub successfully send messages to Watson, give me the response, and then send that data to Initial State even though I was absolutely hammering it. I mean, I hit my 1000 calls a day in less than 5 minutes!

[<< BONUS - Part 6: Add Tweet Locations](BONUS-Part-6.-Add-Tweet-Locations)