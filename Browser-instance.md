A selfbot instance is used to launch pages, and to get/emit functions.

```ts
// Closes the browser.
// Any attempts to use the browser/pages launched by the brower will fail

bot.close()
```


```ts
// Calls the function when browser.emit is called.
// The amount of arguments when calling the function is variable.

bot.on (name: string, function)
```

```ts
// Calls the function stored at that name.
// The amount of arguments is variable.

bot.emit (name: string, ...arguments)
```

```ts
// Same as bot.launch, but it will connect to a browser
// The browser can even be on a different machine.
// NOTE: It will ignore all extension, args and userDataDir

bot.connect: Promise ()
```

You can learn more about how to use pages here: 