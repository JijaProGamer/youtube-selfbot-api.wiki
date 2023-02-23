A page is used to login/logout in google, watch videos, edit videos, or publish videos

```ts
// Closes the page.
// Any attempts to use the page will fail

page.close()
```


```ts
// Clears the cookies on that page, on ALL the domains visited

Promise page.clearCookies()
```

```ts
// returns the cookies of the page in the form of a array

Promise page.getCookies()
```

```ts
// returns the cookies of the page in the form of a string
// Example format: "key1=value1; key2=value2; key3=value3"

Promise page.getFormattedCookies()
```

```ts
// Sets the cookies in the page.
// The argument given is the result of getCookies or getFormattedCookies

Promise page.setCookies (cookies: Array | String)
```

```ts
// Navigates the page to the video, using the following methods:
// direct (Just navigates to the video )
// subscribers ( Goes to the subscribers bar and searches for your video, good for SEO )
// search ( Searches the video, good for SEO )
// suggestions ( Goes to the default page and searches for video, most likely it wont be found)
// (Use suggestions only when subscribed to a channel or the video will probably not be found)

// The methods is an array of the methods you want to use, in the order you want to use
// id is the id of the video
// options is an optional argument only applied for search, subscribers and suggested methods


// title is only applicable for search (optional)
// scroll is applicable for everything except direct, it means how many seconds to scroll before switching search method (optional)
// forceFind is applicable for everything except direct, it will change every url of every video of that search query
// to the search video url. It works for now, but youtube may fix this at any time. (optional)
// filters is only applicable to search. All filters are optional.

options = {
  title: "what to type when searching for the video", // This should not be the exact title of the video
  scroll: 10, // How many seconds to scroll before trying to the next method
  forceFind: true, // Changes all the URLs in the page to the video URL. Youtube may fix this in the future.
  filters: {
    upload_date: "last_hour" | "today" | "this_week" | "this_month" | "this_month", // When was the video released
    type: "video" | "channel" | "playlist" | "movie", // Search type (Only video functional)
    duration: "under_4" | "4-20" | "over_20", // In minutes
    sort_by: "relevance" | "upload_date" | "view_count" | "rating",
    features: ["live", "4k", "hd", "subtitles/CC", "creative_commons", "360", "vr180", "3d", "hdr", "location", "purchased"],
  }
}

// After successfully going to a video, the "newVideoContext" event will be called
// create a "newVideoContext" event by calling browser.on("newVideoContext", your_function)
// The arguments when calling the event are: (page_id, method_used, video_id)

// It will also populate the page.videoInfo object with a object looking like this:

page.videoInfo = {
  viewCount: Integer, // The view count of the video
  duration: Float, // duration in seconds, Infinity if its a livestream
  uploadDate: Date, // a Date object of when the video got published
  url: String, // the url of the video
  isShort: Boolean, // Whatever if a video is a short or not
  isLive: Boolean, // Whatever if a video is a livestream or not
  title: String, // The title of the video
  unlisted: Boolean, // whatever if the video is unlisted or not
  id: String, // the id of the video
  format: {
    resolution: String, // Resolution of the video (144p, 240p, etc)
    quality: String, // The quality of the video (tiny/144p, hd1080, hd720, etc)
    fps: Integer, // The FPS of the video (Default 30 or 15)
    width: Integer, // The width of the video (Default 256)
    height: Integer, // The height of the video (Default 144)
    aspect_ratio: Float, // the aspect ratio of the video (1.77, 1, 2.11, etc)
    size: Float, // The size of the full video at lowest quality in megabits
    mbps: Float, // How many megabits its using per second at lowest quality
    mbpm: Float, // How many megabits its using per minute at lowest quality
  }
}

Promise page.gotoVideo: Promise (methods, id, options)
```

```ts
// Returns a studio context. Used for editing/publishing videos

Promise page.setupStudio: Promise ()
```

```ts
// Returns a google context.
// You need to setup a google context before calling 
// setupStudio or gotoVideo

Promise page.setupGoogle: Promise ()
```

You can learn more about how to use a studio context here: https://github.com/JijaProGamer/youtube-selfbot-api/wiki/Studio-context
You can learn more about how to use a watcher context here: https://github.com/JijaProGamer/youtube-selfbot-api/wiki/Watcher-context
You can learn more about how to use a google context here: https://github.com/JijaProGamer/youtube-selfbot-api/wiki/Google-context