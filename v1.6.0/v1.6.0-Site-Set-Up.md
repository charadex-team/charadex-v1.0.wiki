# Introduction

Since the website has grown in scope, I've provide a very basic overview of JS, CSS, and HTML. While a detailed explanation of every aspect of the site is not feasible, I have included guidance on customization and provided resources for further learning.

Each page has been documented, including their configuration options, to streamline the editing process.

&nbsp;

1. [About HTML, CSS, and JS](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#i-brief-explanation-of-html-css-and-js)
   - [HTML](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#html)
   - [CSS](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#css)
   - [JS](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#js)
1. [Header and Footer](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#ii-header-and-footer)
1. [Pages and Options](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#iii-pages-and-options)
   - [Major Pages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#major-pages)
      - [Index (Homepage)](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#index-homepage)
      - [Masterlist](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#masterlist)
      - [Inventories](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#inventories)
   - [Minor Pages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#minor-pages)
1. [Adding New Information](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up#iv-adding-new-information)

&nbsp;

&nbsp;

# I. Brief Explanation of HTML, CSS and JS

I will be explaining the above topics soley in relation to Charadex, as it would be difficult to cover everything in detail here. However, I _will_ include links to other resources that may be helpful for the development of your site in the future.

&nbsp;

### HTML

HTML is a _Mark Up_ language for browsers to read and render. It's a very simply language to learn and I suggest learning the basics first so I've compiled a few resources for you.

**Resources**
- [What is HTML?](https://www.freecodecamp.org/news/what-is-html-definition-and-meaning/)
- [W3Schools HTML Tutorial](https://www.w3schools.com/html/)
- [Codecademy HTML & CSS Course](https://www.codecademy.com/catalog/language/html-css)

&nbsp;

### CSS

CSS is the language that makes HTML visually appealing. You can use CSS within the HTML document or in a separate document, such as ours located at `styles/charadex.css`.

We are also using a third-party CSS, specifically Bootstrap 4.5.3, which is imported via a CDN. Essentially, it is just a fancy link to the CSS document. Our document is overriding some of this CSS, particularly concerning cards and buttons.

How something looks is generally determined by a class, for example:

**The CSS:** `.card {background-color: #fff;}`
**The HTML:** `<div class="card">I'm a white card.<div>`

The declared `.card` class in the CSS would give the HTML `<div>` a white background. 

I have also set up CSS variables, which you can learn more about [here](https://www.w3schools.com/css/css3_variables.asp). These variables make it easier to edit the styles of the class by changing them all at once using a variable.

**Resources**
- [W3Schools CSS Tutorial](https://www.w3schools.com/css)
- [Codecademy HTML & CSS Course](https://www.codecademy.com/catalog/language/html-css)

&nbsp;

### JS

JavaScript, also known as JS, is an extremely versatile language. It can be utilized to enhance the appearance, interactivity, and user-friendliness of a website. It is a valuable tool, although mastering it can be challenging.

I've created Charadex using [JavaScript ES6](https://www.w3schools.com/js/js_es6.asp), the JavaScript Library, [jQuery](https://jquery.com/), and the js tool, [list.js](https://listjs.com/). 

Learning JS can be challenging, and I recommend completing a course to gain a solid understanding of the fundamentals before attempting to make edits.

**Resources**
- [W3Schools JS Tutorial](https://www.w3schools.com/css)
- [Codecademy JS Course](https://www.codecademy.com/catalog/language/javascript)
- [My Personal Notes](https://docs.google.com/document/d/1JJdhEEnJTAwDWeELOa2CdbeCOByC0R9r0lu7w3YEwo4/edit?usp=sharing) (Warning: I curse a lot)

&nbsp;

&nbsp;

# II. Header and Footer

The header and footer HTML templates are located in the `includes` folder. Our `charadex.js` file has a function designed to incorporate these templates into all sheets containing either `<nav id="header"></nav>` or `<div id="footer"></div>`. This will ensure that any updates will be consistently applied across the entire website.

&nbsp;

&nbsp;

# III. Configuring Site

All JavaScript configurations can be accessed in the `config.js` file located within the `styles` folder. The majority of these options can remain as is, except for the `sheetID` parameter, which should be updated to match your Google Sheet's ID or share link.

The variable `sheetPage` should be named to align with the corresponding sheet that will be used. For example, if you plan to use `masterlist.html`, the variable should be named `masterlist`.

Comprehensive explanations of each available option will be provided in the following sections. Additional details on special options found throughout the pages will also be addressed in their respective sections.

| Option | Input | Description                                                |
| ---------: | :-----: | ---------------------------------------------------------- |
| **sheetPage** | string | The name of the main page being referenced |
| **itemAmount** | number | How many items show up on a page at once |
| **itemOrder** | string | "asc" or "desc" - decides which way the information is ordered |
| **filterColumn** | string | Column you want to filter through |
| **searchFilterParams** | array | Columns you want to search through |
| **fauxFolderColumn** | array | Column that will create the faux folders |

&nbsp;
&nbsp;

## Major Pages

### Index (Homepage)
This page showcases the latest designs, updates on current projects and events, and a list of staff members. If you wish to remove any sections, you can do so by adjusting the number of entries in the `config.js` file to 0 or by removing them directly from the HTML.

**Options**
| Option | Input | Description                                                |
| ---------: | :-----: | ---------------------------------------------------------- |
| promptSheetPage | string | Name of prompt sheet page - already filled out |
| numOfPrompts | number | The number of prompts you wish to show |
| staffSheetPage | string | Name of staff sheet page - already filled out |
| numOfStaff | number | The number of staff you wish to show |
| masterlistSheetPage | string | Name of masterlist sheet page - already filled out |
| numOfDesigns | number | The number of designs you wish to show |

&nbsp;

### Masterlist

This is your species masterlist, it uses the custom `masterlist` function to render due to having multiple ID's and having a transaction log. 

**Extra Options**
| Option | Input | Description                                                |
| ---------: | :-----: | ---------------------------------------------------------- |
| **logSheetPage** | string | The name of the masterlist log sheet - already filled out |

&nbsp;

### Inventories

This is your player inventory, it uses the custom `inventory` function to render users items and transaction logs. 

**Extra Options**
| Option | Input | Description                                                |
| ---------: | :-----: | ---------------------------------------------------------- |
| **itemSheetPage** | string | The name of the item sheet - already filled out |
| **logSheetPage** | string | The name of the inventory log sheet - already filled out |
| **sortTypes** | array | How you want the inventory items to be sorted - anything not listed in this array will be added to the top of the inventory |

&nbsp;

## Minor Pages

**Items**
   > List of all items - uses the basic `charadexLarge` function.

**Traits**
   > List of all traits - uses the basic `charadexLarge` function.

**Species**
   > This page is intended for your personal use as needed. You have the option to delete it and remove the link from the navigation bar as desired.

**World**
   > Similar to the template for species information, this page can be customized to suit your needs. Feel free to delete it and remove the corresponding link from the navigation bar as needed.

**Staff**
   > List of all staff - uses the `charadexSmall` function, meaning it only renders the gallery and has no single cards.

**FAQ**
   > List of all FAQ questions and answers - uses the basic `charadexLarge` function.

**Terms**
   > Another page for customization to fit your preferences. I've included general terms as a starting point for your convenience, and I encourage you to review and tailor them to meet your specific requirements.

**404**
   > This is a basic page that can be customized as a 404 Error page for Github Pages. Feel free to make any necessary edits or adjustments.

&nbsp;

&nbsp;

# IV. Adding New Information

If you add a new column to your sheet, then you will need to edit the HTML to render it on the site as well. List.JS uses classes to fill in information. For example: `<span class="owner"></span>` will render the name of the Owner. 

**Other notes:**
- The class name should be all one word in lowercase. So a column named something like **Design Type** should be `class="designtype"`.
- Said elelment does not have to be a `<span></span>`, it can be any element with the `class="[yourclass]"`.
- It will overwrite any text in said element. If you want to add something at the beginning or ending, try something like `<span><span class="worth"></span> USD</span>`
- I've created custom areas such as `Transaction Logs` and user's `Items` - these act similar to list.js but they need to keep their ID's to work properly. Otherwise, you can customize them to your liking.

**Below is an example of a new item:**
```html
<!-- Item -->
<div class="d-flex justify-content-between mb-2">
  <b class="text-muted">Traits</b>
  <span class="trait"></span>
</div>
```