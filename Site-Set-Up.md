# I. Masterlist Options

&nbsp;

There is a small portion of script called 'yourOptions' near the top of the HTML file. It has a couple of settings to help you customize your masterlist.

&nbsp;

```js
let yourOptions = {

  // Sheet Information
  sheetID: "1NclmNdLUJkv92tsOwbrtJPK31TniXUIplhfLF6nHVpQ",
  sheetPage: "",

  // Amount of items shown on the page. Default is 12.
  itemAmount: 12,

  // Ascending  (1 2 3) || asc
  // Descending (3 2 1) || desc
  itemOrder: "desc",

  // Columns the search looks through by default
  searchParams: ['id', 'owner', 'artist', 'designer'],

  // Creates 1 URL parameter that will filter the list based on a
  // column of your choosing.
  urlFilterParam: 'species',

};
```

&nbsp;

I have added explanations to them in the actual code (as seen above), but just in case, I'll expand on them here.

&nbsp;

| Variable Name | Type | Description                                                |
| ------------- | ---- | ---------------------------------------------------------- |
| `sheetID` | String | Should be a link to your sheet or just the ID in quotations. |
| `sheetPage` | String | Should the name of the page in your Google Sheet that you plan on using for the masterlist. If you are using an old sheet for an old version of charadex, the name of this page should just be 'Masterlist'.  |
| `itemAmount` | Number | Amount of entries you want shown in the gallery. The more you show, the slower it becomes so stick to around 12-18. |
| `itemOrder` | String | Which way the masterlist is ordered - 'asc' for ascending order or 'desc' for desending order. |
| `searchParams` | Array | The columns that the search will look through by default. |
| `urlFilterParam` | String | Creates a URL parameter (the ?[word]= in the url) that will filter through the list based on whatever column you choose. I made it specifically to sort through species but I'm sure it'll have its other uses! |

&nbsp;

---

&nbsp;

# II. Adding New Information

&nbsp;

If you add a new column to your sheet, then you will need to edit the HTML to render it on the site as well. List.JS uses classes to fill in information. For example: `<span class="owner"></span>` will render the name of the Owner. 

&nbsp;

Other notes:
- The class name should be all one word in lowercase. So a column named something like **Design Type** should be `class="designtype"`.
- Said elelment does not have to be a `<span></span>`, it can be any element with the `class="[yourclass]"`.
- It will overwrite any text in said element. If you want to add something at the beginning or ending, try something like `<span><span class="worth"></span> USD</span>`

&nbsp;

Below is an example of a new item:

```html
<!-- Item -->
<div class="d-flex justify-content-between mb-2">
  <b class="text-muted">Traits</b>
  <span class="trait"></span>
</div>
```

&nbsp;

---

&nbsp;

# III. Other Notes

&nbsp;


I will not be breaking down the HTML or CSS, although if someone else would like to do that instead, I wouldn't mind orz You can make an [issue](https://github.com/cheeriko/charadex/issues) with the type up and I'll past it here.

I tried to mark everything up with comments but again, I'm absolutely no good at explaining things. If you remove something and it messes everything up, best to recopy, paste, and try try again.

&nbsp;

---