## Download
First, you can add this repository to the root of your project `build.gradle` file under the **`allprojects`**.

```gradle
allprojects {
  repositories {
   ...
   maven { url 'https://jitpack.io' }
  }
}
```

Then, add this dependency to the `build.gradle` file in app directory.

```gradle
dependencies {
    implementation "com.github.ivanisidrowu.KtRssReader:kotlin:v2.0.2"
}
```


## Data Models

Before we get into the basic API usage, let's talk about the data models in KtRssReader. KtRssReader provides 4 model classes and custom annotations for you to get different kinds of tags you need. You can check on [Data Models](https://github.com/ivanisidrowu/KtRssReader/wiki/Data-Models).

## Parsers

We provide 4 general parsers, `RssStandardParser`, `GoogleParser`, `ITunesParser`, and `AutoMixParser`.
Those 4 parsers will output the [data models](https://github.com/ivanisidrowu/KtRssReader/wiki/Data-Models) we mentioned.

For example,
```kotlin
val rssModel: RssStandardChannel = RssStandardParser().parse()
val googleModel: GoogleChannel = GoogleParser().parse()
val itunesModel: ITunesChannel = ITunesParser().parse()
val model: AutoMixChannel = AutoMixParser().parse()
```

## Custom Data and Parsers

We will release this feature in the next release! 😁

## Samples

You can check out our **[tests](https://github.com/ivanisidrowu/KtRssReader/tree/master/kotlin/src/test/java/tw/ktrssreader/kotlin)** as samples.

