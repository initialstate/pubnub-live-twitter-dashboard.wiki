Time to look at our dashboard! We need to create a bucket with the bucket key from our script like we did in Part 3.

So click the +cloud icon at the top of your bucket shelf to create a new streaming bucket. Name your bucket and check the "Configure Endpoint Keys" box to specify the bucket key.

This must match the key you just sent through PubNub so enter "pubnubtrump". I named my bucket "Trump Twitter 🐦".

Click the "Create" button at the bottom and the new bucket should be listed at the top of your shelf.

Click on that bucket and you should see Tiles pop up for Tweet, Positive Level, Neutral Level, Negative Level, and Score.

<p align=center>
<img width="70%" src="https://cloud.githubusercontent.com/assets/10930201/23812017/4534d34e-059e-11e7-9448-e47898f579c3.png">
</p>

If you want to make your dashboard both more informative _and_ attractive, keep reading!

You can find [support articles on what you can do in Tiles](http://support.initialstate.com/knowledgebase/topics/102613-tiles), but I'm going to walk through the main things I changed with links to the relevant support article:
<p align="center">
<img width="70%" src="https://cloud.githubusercontent.com/assets/10930201/23805067/122dc58a-0582-11e7-8a39-6ee9dbe6ecf2.png">
</p>

1. [Resized and moved my tiles](http://support.initialstate.com/knowledgebase/articles/750759-tiles-resizing-and-moving)

2. Changed all the level tiles to [Gauge graphs](http://support.initialstate.com/knowledgebase/articles/912186-tiles-data-view-type-gauge)

3. Changed the score tile to a [Summary (Last) graph](http://support.initialstate.com/knowledgebase/articles/1085029-tiles-data-view-type-summary-statistics)

4. [Added another score tile](http://support.initialstate.com/knowledgebase/articles/871248-tiles-add-a-tile) as a [Line graph](http://support.initialstate.com/knowledgebase/articles/921213-tiles-data-view-type-line-graph) with a zero baseline for reference (added signal "=[Score]*0" using [Real-time Expressions](http://support.initialstate.com/knowledgebase/articles/1093237-real-time-expressions-introduction)).

5. Added an "Overall Sentiment" Summary (Last) tile using [value mapping](http://support.initialstate.com/knowledgebase/articles/1135318-real-time-expressions-map-values-to-emojis): =([Score]>.25:"😀") | ([Score]<-.25:"😠") | ([Score]:"😐")

6. Added a [Pie chart (Count of events by value)](http://support.initialstate.com/knowledgebase/articles/1085047-tiles-data-view-type-pie-chart) based on [value mapping](http://support.initialstate.com/knowledgebase/articles/1135318-real-time-expressions-map-values-to-emojis): =([Score]>.5:"😀") | ([Score]<-.5:"😠") | ([Score]:"😐")

7. Added a [Line graph](http://support.initialstate.com/knowledgebase/articles/921213-tiles-data-view-type-line-graph) of all 3 sentiments types [smoothed](http://support.initialstate.com/knowledgebase/articles/1093639-real-time-expressions-smooth-out-a-noisy-line-gra) for better visibility

And now you have a beautiful dashboard that updates in real-time! It's also interactive - mouse over the different tiles to see signal names and values:

![pubnubgifhover](https://cloud.githubusercontent.com/assets/10930201/23862496/24e6ca36-07db-11e7-908e-6e3f4546a345.gif)

> Note: Using Real-Time Expressions requires either a [Personal or Professional plan from Initial State](http://support.initialstate.com/knowledgebase/articles/747096-pricing-tiers)

[<< Part 4: The Code](Part-4.-The-Code) - [BONUS - Part 6: Add Tweet Locations >>](BONUS-Part-6.-Add-Tweet-Locations)