Before we get into the basic API usage, let's talk about the data models in KtRssReader. KtRssReader provides 4 model classes and custom annotations for you to get different kinds of tags you need.

### RSS 2.0 Standard Format

[`RssStandardChannelData`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L45) / [`RssStandardChannel`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L22): To get tags and values from [RSS 2.0 standard](https://cyber.harvard.edu/rss/rss.html).

### iTunes Podcast Format

[`ITunesChannelData`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L80) / [`ITunesChannel`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L68): To get [iTunes](https://help.apple.com/itc/podcasts_connect/#/itcb54353390) tags from a source.

### Google Play Podcast Format

[`GoogleChannelData`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L120) / [`GoogleChannel`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L111): To get [Google Play](https://support.google.com/podcast-publishers/answer/9889544?hl=en) tags.

### Auto Mix Data

[`AutoMixChannelData`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L161) / [`AutoMixChannel`](https://github.com/ivanisidrowu/KtRssReader/blob/master/kotlin/src/main/java/tw/ktrssreader/kotlin/model/channel/Channels.kt#L148): It automatically merges tags by the following order: `RSS 2.0 -> iTunes -> Google Play`.

The first tags it will look into are RSS 2.0 standard tags, if RSS 2.0 doesn't have usable values, the parser will look for iTunes tags as an alternative source. Then, if even iTunes tags don't have usable values, the parser will eventually look for Google Play tags as the second alternative source. For example, we got `<image>` tag in the RSS source. We would like to find usable values of the image. So the parser will look for values by the order of `<image>`, `<itunes:image>`, and `<googleplay:image>`. For merging tags, `AutoMixChannelData` will automatically merge data by their tag names without the platform prefixes. View the tag mapping table [here](https://github.com/ivanisidrowu/KtRssReader/blob/master/TAGS_MAPPING_TABLE.md).

In short, `AutoMixChannelData` and `AutoMixChannel` can provide you the union set of all tags and values from all formats.