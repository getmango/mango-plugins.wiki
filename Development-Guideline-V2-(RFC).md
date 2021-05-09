## Types

A type is a JavaScript object with required and optional properties. Here we define some types that will be used through out this documentation.

`Manga`

A manga series in your plugin.

|Key|Type|Description|Required|
|---|---|---|---|
|id|string|A unique ID of the manga|true|
|title|string||true|
|description|string|||
|authors|Array\<string\>|||
|cover_url|string|||
|tags|Array\<string\>|||

`Chapter`

A downloadable chapter in your plugin.

|Key|Type|Description|Required|
|---|---|---|---|
|id|string|A unique ID of the chapter|true|
|title|string||true|
|pages|number|Number of pages in the chapter|true|
|manga_title|string|Title of the manga containing this chapter|true|
|volume|string|The volume number||
|chapter|string|The chapter number||
|groups|Array\<string\>|A list of group names||
|language|string|||
|tags|Array\<string\>|||

Note that the chapter ID must be universally unique within your plugin. You can't have two chapters (even in different manga) with the same ID.

`Page`

A downloadable page in a chapter.

|Key|Type|Description|Required|
|---|---|---|---|
|url|string||true|
|filename|string|The unique filename of the page|true|
|headers|object<string, string>|The headers to use when downloading the page||

## Helper Functions

Mango provides some helper functions for you to use in your plugin script. They can be accessed from the `mango` object.

- `mango.get(url, [headers])`

This function sends a GET request to `url`, and optionally you can pass in a second parameter `headers`. It returns an object with the following fields: `body`, `status_code`, and `headers`.

Example:

```js
mango.get('https://github.com');

// returns the following object
{
  status_code: 200,
  body: "<!DOCTYPE html><html lang=\"en\"> ... </html>",
  headers: {
    "content-type": "text/html; charset=utf-8",
    "server":"GitHub.com",
    // ...
  }
}
```

- `mango.post(url, body, [headers])` (Mango version > v0.18.0)

This function sends a POST request to `url`. The request `body` can be defined with the second parameter, and the third parameter `headers` is optional. It returns an object with the following fields: `body`, `status_code`, and `headers`.

Example:

```js
mango.post('https://httpbin.org/anything', "Test Body", {"Header1": "Value1", "Header2": "Value2"});

// sends the following data
{ 
  'data': 'Test Body'
  'headers': { 
    'Accept-Encoding': 'gzip, deflate',  
    'Content-Length': '9',  
    'Header1': 'Value1',  
    'Header2': 'Value2',  
    'Host': 'httpbin.org',  
    'User-Agent': 'Crystal'
    // ...
  }
}

// receives the following data
{
  "status_code": 200,
  "body": { 
    'data': 'Test Body'
    'headers': { 
      'Accept-Encoding': 'gzip, deflate',  
      'Content-Length': '9',  
      'Header1': 'Value1',  
      'Header2': 'Value2',  
      'Host': 'httpbin.org',  
      'User-Agent': 'Crystal'
    },  
    'json': null,  
    'method': 'POST'
  },
  "headers": {
    "Content-Type": "application/json",
    "Server": "gunicorn/19.9.0",
    // ...
  }
}
```

- `mango.css(html, selector)`

This function applies the CSS `selector` and returns an array of matched HTML elements. An empty array is returned when no match is found. 

Example:

```js
mango.css('<ul><li>A</li><li>B</li><li>C</li></ul>', 'li');

// returns the following array
["<li>A</li>", "<li>B</li>", "<li>C</li>"]
```

- `mango.text(html)`

This function returns the inner text of `html`. An empty string is returned when the HTML contains no text.

Example:

```js
mango.text('<a href="https://github.com">Click Me<a>');

// returns the following string
"Click Me"
```

- `mango.attribute(html, attr)`

This function returns the `attr` attribute of the outmost node. If no matched attribute is found, it returns `undefined`.

Example:

```js
mango.attribute('<a href="https://github.com">Click Me<a>', 'href');

// returns the following string
"https://github.com"
```

- `mango.storage(key, [val])`

This function can be used to store and retrieve key/value pairs. The data is stored in `storage.json` in your plugin folder, and Mango will not modify its content.

Usage:

```js
// This stores the login token
mango.storage('login-token', '9fa35e3588c15bf4cc13ee1f4d5043ab');

// This retrieves the login token
var token = mango.storage('login-token');

// If the key does not exist, the function returns `undefined`
mango.storage('heyo'); // undefined
```

- `mango.settings()`

This function returns the `settings` property defined in `info.json`. An empty object is returned when the property is not defined. For example, in your plugin's README, you may ask the user to paste their credentials for a website into the `settings` property, and in your script you can load the credentials with this function and perform authentication.

Usage:

```js
var settings = mango.settings();

if (!settings.username || !settings.password) {
  // error handling
  // ...
}

// Use the values defined in settings
var token = myAwesomeLoginFunction(settings.username, settings.password);
```

- `mango.raise(msg)`

This function raises an exception with error message `msg` in the upstream Crystal method.