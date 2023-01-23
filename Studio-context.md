#You need to log into google before calling any function on this page


```ts
// Publishes a subtitle to your video
// NOTE: This feature is not completed yet. Do not use it.

// id is the ID of the video
// language is the language of the subtitle
// type is the type of the subtitle (file or text)
// sub is the file of the subtitle or the text of the subtitle
// (file for manual subtitle files and text for auto syncing subtitle)

Promise context.uploadSubtitles(id, language, type, sub)
```

```ts
// Uploads a video to youtube (Shorts and normal videos)
// Livestreams won't be supported for a few months 

// The first argument (string) is the path to the video to upload
// The second argument (string, max 100 letters) is the video title

// The third argument (optional, Object) looks like this:

opts = {
  description: "this is a very good description", // max 5000 letters
  language: "Chinese", // Default is English
  category: "Gaming", // Default is Entertainment
  tags: [], // Which tags to use for the video
  playlists: [], // In which playlists the video to be, will create if it doesn't exist

  adultOnly: true | false, // If the video is only for adults (Not available on shorts)
  youtubeKids: true | false, // If the video will be available on youtube kids (Not comatible with adultOnly)
  paidPromotion: true | false, // If the video includes a paid promotion,

  privacy: "schedule" | "public" | "private" | "unlisted", // Privacy to use on video (default public)
  premiere: true | false, // If the video should be published as a premiere (only on public and schedule privacy)
  scheduleDate: Date, // When to launch the video (Must be a date object in the future)

  thumbnail: "path/to/thumbnail.png", // A path to the video thumbnail
}

Promise context.upload(videoPath, title, opts)

// It returns the ID of the new video
```