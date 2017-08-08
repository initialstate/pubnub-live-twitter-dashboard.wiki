![pubnublogo2014](https://cloud.githubusercontent.com/assets/10930201/23719479/367f4ada-0401-11e7-9e0e-a9b059eeb619.png)

The key to this entire project is [PubNub](https://www.pubnub.com/). Their slogan, "Realtime Apps Made Simple", is true. They provide over 70 [SDKs](https://www.pubnub.com/docs#all-sdks-home) and have plenty of pre-connected services in the form of ["Blocks"](https://www.pubnub.com/blocks-catalog/). These blocks are basically bits of code that process your data before or after it's sent to it's destination - no server needed!

We will be using both the [IBM Watson Sentiment Analysis block](https://www.pubnub.com/blocks-catalog/group-sentiment-analysis/) and the [Initial State block](). We will also be using [PubNub's live Twitter stream](https://www.pubnub.com/developers/realtime-data-streams/twitter-stream/).

> Note: PubNub's Twitter stream only pulls in 50 messages a second ("only" 😂) compared to the 6,000 that actually come in. I chose to use it instead of the Twitter API because I'm already throttling the number of messages I send to IBM Watson's sentiment analysis to just 1,000/day to stay within their free trial guidelines (I was meeting this cap after about an hour of running the script unregulated). If you're interested in sifting through **all** of the tweets every second because you have a less popular keyword, _or_ if you're paying for IBM's services, checkout the last section: [**BONUS - Part 7**: The Unlimited Stream](BONUS-Part-7.-The-Unlimited-Stream)

# Getting Started

First things first, you need to create a PubNub account. You can register here: [https://admin.pubnub.com/#/register](https://admin.pubnub.com/#/register)

<img width="30%" alt="screen shot 2017-03-08 at 1 57 55 pm" align="left" src="https://cloud.githubusercontent.com/assets/10930201/23722931/d7ad1120-040c-11e7-8e7f-6d769180cc35.png">Once you're in and on the main page, scroll down to create an app. Apps are basically treated like projects, so each one has unique keys and blocks. Enter the name you want for your app (I named mine "Current Emotion in US") and click "Create New App". Click on your new app!

You will be taken to the "Key Info" page for your app. We'll need these keys later! Click on the Key box (should be named "Free") to be taken to where you can enable features for said key set. Under the "Application add-ons" section, click on the slider next to "PubNub Blocks" to turn them on.

<img width="100%" alt="screen shot 2017-03-08 at 2 45 50 pm" src="https://cloud.githubusercontent.com/assets/10930201/23723225/f8d46910-040d-11e7-8d7f-39b8a0ae92f7.png">

# Blocks

Click on the "Blocks" tab on the left hand side of the page. Here is where our Watson and Initial State code is going to go.

Create a block and name it - I just called mine "Sentiment". You should only have one key option because we didn't create any extra. Click "Create".

<p align="center">
<img width="50%" alt="screen shot 2017-03-08 at 2 39 47 pm" src="https://cloud.githubusercontent.com/assets/10930201/23723266/1e2fbeda-040e-11e7-8427-826b632af73f.png">
</p>

Click on your new block to be taken to its event handlers. Since you haven't created any yet, you will be prompted to. 

<img width="100%" alt="screen shot 2017-03-08 at 2 51 29 pm" src="https://cloud.githubusercontent.com/assets/10930201/23723434/c9489cf6-040e-11e7-9f60-e36979224b9f.png">

# IBM Watson Event Handler

Name this one "IBM Watson" and name the channel "sentiment-analysis". Select "Before publish or fire" as the type.

<p align="center">
<img width="50%" alt="screen shot 2017-03-08 at 3 31 17 pm" src="https://cloud.githubusercontent.com/assets/10930201/23724996/7c719292-0414-11e7-9edc-d99c82d0c376.png">
</p>

You'll be taken to a page with a code box and debug console. We are going to replace all of the code inside of the box with code for the [IBM Watson: Sentiment and Context Analysis block](https://www.pubnub.com/docs/blocks-catalog/group-sentiment-analysis). You can copy the old code [here](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/IBMWatson.js) if using IBM's Alchemy API, but I suggest copying directly from PubNub's new block code. _PubNub just updated this block to reflect the changes to the IBM Sentiment Analysis handler_.

Click the save icon to keep your changes. We're going to add our Watson API key later.

# Initial State Event Handler

Click the "+" next to the IBM Watson tab. We can now create the Initial State event handler. I named it "Initial State" with the channel name "initial-state-streamer". Select "After publish or fire" as the type.

<p align="center">
<img width="50%" alt="screen shot 2017-03-08 at 3 31 42 pm" src="https://cloud.githubusercontent.com/assets/10930201/23724961/5dc40c1c-0414-11e7-8dd9-74a123650c6d.png">
</p>

Replace this handler's code with the code for the [Initial State block](https://www.pubnub.com/blocks-catalog/initial-state-visualize-iot-data/). You can copy this code from the [InitialState.js file](https://github.com/initialstate/pubnub-live-twitter-dashboard/blob/master/InitialState.js).

Click the save icon to keep your changes. We're going to add our Initial State access key later.

Let's setup our IBM Bluemix account so we can use their sentiment analyzer!

[<< Introduction](Home) - [Part 2: IBM Bluemix Setup >>](Part-2.-IBM-Bluemix-Setup)