# Functions that require no google authentication

Whenever a video state is changed, browser.emit("videoStateChanged", lastState, newState) will be called.
If it wasn't fired before, lastState will be undefined.
newState could be: PLAYING, PAUSED, FINISHED or BUFFERING

This event is mostly used to see if a video/livestream finished.

```ts
// Returns the supported resolutions
// NOTE: Short videos will return a blank array

// Example of result: [ 'hd1080', 'hd720', 'large', 'medium', 'small', 'tiny', 'auto' ]
Promise context.resolutions()
```

```ts
// Changes the quality of the video
// Default is "tiny"
// The value can be anything in the array returned by context.resolutions

Promise context.setResolution(quality)
```

```ts
// Pauses the video

Promise context.pause()
```

```ts
// Plays the video

Promise context.play()
```


```ts
// Seeks the video
// time is the time to seek
// if time is bigger than the video length the video will stop
// minimum 0

Promise context.seek(time)
```


```ts
// Returns the current time of the video

Promise context.time()
```

```ts
// Returns the current duration of the video
// NOTE: If a ad is playing, it will return the duration of the ad

Promise context.duration()
```

```ts
// Returns an object if an ad is playing
// Example of an object returned: 

// if the ad is an small banner:

ad = {
  type: "small"
}

// If the ad is an video and the ad didn't finish yet:

ad = {
  type: "video", 
  canSkip: false, // If it can skip now
  skipIn: Integer, // In how many seconds it can skip
  currentTime: Float, // The curent time of the ad
  duration: Float, // the duration of the ad
}

// If the ad is an video and the ad finished:

ad = {
  type: "video", 
  canSkip: true, // If it can skip now
  duration: Float, // the duration of the ad
}

// If there is no ad:

ad = {
  type: undefined
}

Promise context.isAdPlaying()
```

```ts
// Skips the ad on the screen (can only skip one ad at a time)
// If force is true then it will put the ad's time to 100% so it will forcefully skip it
// If you force skip a ad you won't receive money from that ad play

Promise context.skipAd(force)

// It returns a Boolean based on if it skipped any ad or not
```

# Functions that require google authentication

```ts
// Likes the video
// NOTE: If its liked already it will remove the like

Promise context.like()

// It returns a Boolean based on if it successfully liked 
```

```ts
// Dislike the video
// NOTE: If its disliked already it will remove the like

Promise context.dislike()

// It returns a Boolean based on if it successfully disliked 
```

```ts
// Make a comment on the video
// Supports short videos, normal videos and livestreams
// Will error if the video doesn't allow comments
// NOTE: The pin and heart arguments are ignored

// the message argument is a string of what to type in the new comment
// The pin argument is if it will pin the comment (Video author only, disabled for now)
// The heart argument is if it will heart the comment (Video author only, disabled for now)

Promise context.comment(message, pin, heart)
```