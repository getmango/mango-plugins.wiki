First of all, thank you for your interest in contributing! Please read this guideline carefully before you start working on your plugin.

Your plugin folder should follow the following structure

```
.
├── index.js
├── info.json
└── README.md
```

### `index.js`

Thanks to [Duktape](https://github.com/svaarala/duktape) and [duktape.cr](https://github.com/jessedoyle/duktape.cr), the plugins can be written in simple JavaScript. The `index.js` file defines the logic of the plugin. However, due to some technical limitations, there's no ES6 syntax support ([duktape#2261](https://github.com/svaarala/duktape/issues/2261)), and you cannot `require` other modules in your script ([duktape.cr#55](https://github.com/jessedoyle/duktape.cr/issues/55)).

The JS script should at least define three functions: `search(query)`, `selectChapter(id)` and `nextPage()`. We will go through them one by one.

#### `search(query)`

The function is called by Mango when the user searches something on the plugin download page (`/download/plugins`), and `query` is a string containing the user's input.

The function should return a JSON stringified object with two fields: `title` and `chapters`. `title` should be the Manga's title, and `chapters` should be an array containing some objects, where each object represents a chapter in that manga. Each chapter object should have at least two fields: `id` and `title`. `id` is a unique ID of the chapter containing only alphanumerical characters and underscores, and `title` is the title of the chapter.

Here's an example:

```js
return JSON.stringify({
  title: 'One Punch Man',
  chapters: [
    {
      id: '866961',
      title: 'Ch. 131 - Heroes Never Lose'
    },
    {
      id: '952595',
      title: 'Ch. 132 - Something Huge'
    },
    // ...
  ]
});
```

Note that the chapter objects can contain other options fields like time uploaded and languages, and these fields will be displayed in the table on the download page.

#### `selectChapter(id)`

This function is called by Mango when it starts to download a chapter with `id`. It should return a JSON stringified object with two fields: `title` and `pages`. `title` is the title of the chapter to be downloaded, and `pages` is the number of images in the chapter.

Here's an example:

```js
return JSON.stringify({
  title: 'Ch. 132 - Something Huge',
  pages: 25
});
```

#### `nextPage()`

This function is called by Mango when it starts to download a page of the selected chapter. It should return a JSON stringified object with two fields: `url` and `filename`. `url` is the URL to the image file, and `filename` is the filename of the image to be downloaded. Optionally, you can add the third field `headers`, which is an object representing the headers to use when downloading the image.

Here's an example:

```js
return JSON.stringify({
  url: 'https://domain.tld/path/file.jpg',
  filename: 'file-01.jpg',
  headers: {
    'User-Agent': 'Mozilla/5.0 (Macintosh; Intel Mac OS X 10.15; rv:79.0) Gecko/20100101 Firefox/79.0'
  }
});
```

#### Helper Functions

Mango provides some helper functions for you to use in your plugin script. They can be accessed from the `mango` object.

- `mango.get(url)`

This function sents a GET request to `url`, and optionally you can pass in a second parameter `headers`. It returns an object with the following fields: `body`, `status_code` and `headers`.

- `mango.css(html, selector)`

This function 