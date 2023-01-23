A selfbot instance is used to launch a independent browser, or to get a ID of a video from its URL.

If you try to launch multiple browsers from a single selfbot instance without closing the old
browser then unexpected scenarios may happen (Crashes, unexpected bugs, etc)

These are the functions supported by the selfbot instance:

```ts
// Returns the ID of a video
// From any kind of youtube video

bot.getID: string (url: string)
```


```ts
// returns a Promise that will resolve with the new modified browser
// the Promise will reject if there is any error when launching the browser

bot.launch: Promise ()
```

```ts
// Same as bot.launch, but it will connect to a browser
// The browser can even be on a different machine.
// NOTE: It will ignore all extension, args and userDataDir

bot.connect: Promise ()
```

You can learn more about how to use the browsers here: https://github.com/JijaProGamer/youtube-selfbot-api/wiki/Browser-instance