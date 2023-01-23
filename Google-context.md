You need a google context to login and logout into google
When creating a google context it will check if its already logged in

This is how context.currentAccount looks like after creating the context:

If logged out:
```
currentAccount = {
  email: "",
  password: "",
  cookies: [],
  formatted_cookies: "",
  loggedIn: false,
}
```

If logged in:
```
currentAccount = {
  email: "email@site.com", // Email of the account
  password: "", // Always a empty string when just setting up the context
  cookies: [{name: "cookie1", value: "value1"}, {name: "cookie2", value: "value2"], // Array of the cookies of the account 
  formatted_cookies: "cookie1=value1; cookie2=value2", // Formatted string of the cookies
  loggedIn: false,
}
```


# Functions

```ts
// clears the cookies across ALL pages and domains visited by a browser
// and sets context.currentAccount to a account with default values

// This is how currentAccount will look like after logging out:

currentAccount = {
  email: "",
  password: "",
  cookies: [],
  formatted_cookies: "",
  loggedIn: false,
}

Promise context.logout()
```

```ts
// Logs into google
// The first argument (optional if cookies are provided and are good) is an object of the form

accountInfo = {
  email: "email@site.com", // Email of the account
  password: "Your_password_123", // Password of the account
}

// The second argument (optional if accountInfo is provided) is an Array/String
// returned by page.getCookies() or page.getFormattedCookies()

// Using cookies is the best way to login, and you should use accountInfo only once per account
// to clear suspicion from google and to login faster without issues

Promise context.login(accountInfo, cookies)

// If the password is incorrect or the bot got detected by google, the "loginFailed" event will be called
// create a "newVideoContext" event by calling 
browser.on("loginFailed", your_function)
// The arguments when calling the event are: (page_id, {header, instructions})


// If the bot receives a 2FA when trying to log in, the "loginCode" event will be called
// create a "loginCode" event by calling 
browser.on("loginCode", your_function)
// The arguments when calling the event are: (page_id, code)

// in a maximum of 5 seconds, the "handlingCode" event must be called
// call the "handlingCode" even by using:
browser.emit("handlingCode", true | false) 
// if false it will instantly reject the login attempt, be sure to catch that
// if handlingCode is not called in a maximum of 5 seconds it will also reject


// You have a unlimited amount of time to call the "codeHandled" or the "cancelCodeHandling" events
// If you call the "codeHandled" event the login attempt will continue, if you call "cancelCodeHandling"
// the login attempt will cancel



// It will also populate the page.videoInfo object with a object looking like this:

context.currentAccount = {
  email: "email@site.com", // Email of the account
  password: "", // Always a empty string when just setting up the context
  cookies: [{name: "cookie1", value: "value1"}, {name: "cookie2", value: "value2"], // Array of the cookies of the account 
  formatted_cookies: "cookie1=value1; cookie2=value2", // Formatted string of the cookies
  loggedIn: false,
}
```