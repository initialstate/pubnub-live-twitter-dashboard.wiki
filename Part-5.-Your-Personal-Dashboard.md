Time to look at our dashboard! We need to create a bucket with the bucket key from our script like we did in Part 3.

So click the +cloud icon at the top of your bucket shelf to create a new streaming bucket. Name your bucket and check the "Configure Endpoint Keys" box to specify the bucket key.

This must match the key you just sent through PubNub so enter "pubnubtrump". I named my bucket "Trump Twitter 🐦".

Click the "Create" button at the bottom and the new bucket should be listed at the top of your shelf.

Click on that bucket and you should see Tiles pop up for Tweet, Positive Level, Neutral Level, Negative Level, and Score.

<p align=center>
<img width="70%" src="https://cloud.githubusercontent.com/assets/10930201/23812017/4534d34e-059e-11e7-9448-e47898f579c3.png">
</p>

If you want to make your dashboard both more informative _and_ attractive, keep reading!

You can find [support articles on what you can do in Tiles](https://support.initialstate.com/hc/en-us/articles/360002665692-Introduction-to-Tiles?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Tiles%20Support), but I'm going to walk through the main things I changed with links to the relevant support article:
<p align="center">
<img width="70%" src="https://cloud.githubusercontent.com/assets/10930201/23805067/122dc58a-0582-11e7-8a39-6ee9dbe6ecf2.png">
</p>

1. [Resized and moved my tiles](https://support.initialstate.com/hc/en-us/articles/360002734012-Resizing-Moving?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Move%20Tiles%20Support)

2. Changed all the level tiles to [Gauge graphs](https://support.initialstate.com/hc/en-us/articles/360002741552-Data-View-Type-Gauge?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Gauge%20Tile%20Support)

3. Changed the score tile to a [Summary (Last) graph](https://support.initialstate.com/hc/en-us/articles/360002756371-Data-View-Type-Summary-Statistics-?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Summary%20Tile%20Support)

4. Added another score tile as a [Line graph](https://support.initialstate.com/hc/en-us/articles/360002756851-Data-View-Type-Line-Graph?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Line%20Graph%20Support) with a zero baseline for reference (added signal "=[Score]*0" using [Real-time Expressions](https://support.initialstate.com/hc/en-us/articles/360002999932-Introduction-to-Real-Time-Expressions?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Expressions%20Support)).

5. Added an "Overall Sentiment" Summary (Last) tile using [value mapping](https://support.initialstate.com/hc/en-us/articles/360003152772-Map-Values-to-Emojis?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Map%20to%20Emoji): =([Score]>.25:"😀") | ([Score]<-.25:"😠") | ([Score]:"😐")

6. Added a [Pie chart (Count of events by value)](https://support.initialstate.com/hc/en-us/articles/360002804491-Data-View-Type-Pie-Chart?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Pie%20Chart%20Support) based on [value mapping](https://support.initialstate.com/hc/en-us/articles/360003152772-Map-Values-to-Emojis?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Map%20to%20Emoji): =([Score]>.5:"😀") | ([Score]<-.5:"😠") | ([Score]:"😐")

7. Added a [Line graph](https://support.initialstate.com/hc/en-us/articles/360002756851-Data-View-Type-Line-Graph?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Line%20Graph%20Support) of all 3 sentiments types [smoothed](https://support.initialstate.com/hc/en-us/articles/360003153452-Smooth-Out-a-Noisy-Line-Graph?utm_source=github&utm_medium=article&utm_campaign=%5BS%5D%20-%20%5BTut%5D%20-%20Pubnub%20Twitter%20Dashboard%20-%20%5BFUS%5D%20-%20Smoothe%20Support) for better visibility

And now you have a beautiful dashboard that updates in real-time! It's also interactive - mouse over the different tiles to see signal names and values:

![pubnubgifhover](https://cloud.githubusercontent.com/assets/10930201/23862496/24e6ca36-07db-11e7-908e-6e3f4546a345.gif)

[<< Part 4: The Code](Part-4.-The-Code) - [BONUS - Part 6: Add Tweet Locations >>](BONUS-Part-6.-Add-Tweet-Locations)