A browser instance is used to launch pages, and to get/emit functions.

```ts
// Closes the browser.
// Any attempts to use the browser/pages launched by the brower will fail

browser.close()
```


```ts
// Calls the function when browser.emit is called.
// The amount of arguments when calling the function is variable.

browser.on (name: string, function)
```

```ts
// Calls the function stored at that name.
// The amount of arguments is variable.

browser.emit (name: string, ...arguments)
```

```ts
// Clears the cookies and localStorage for youtube and google
// to prevent tracking between workers

browser.clearStorage: Promise ()
```

```ts
// Launches a new page

browser.newPage: Promise ()
```

You can learn more about how to use pages here: https://github.com/JijaProGamer/youtube-selfbot-api/wiki/Page-instance