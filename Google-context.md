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

Promise page.login(accountInfo, cookies)
```