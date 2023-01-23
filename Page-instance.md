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

Promise page.setCookies (cookies: Array)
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

options = {
  videoInfo: "what to type when searching for the video", // This should not be the exact title of the video
  scroll: 10, // How many seconds to scroll before trying to the next method

}

// After successfully going to a video, the "newVideoContext" event will be called
// create a "newVideoContext" event by calling browser.on("newVideoContext", your_function)
// The arguments when calling the event are: (page_id, method_used, video_id)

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

You can learn more about how to use a studio context here: 
You can learn more about how to use a watcher context here: 
You can learn more about how to use a google context here: 