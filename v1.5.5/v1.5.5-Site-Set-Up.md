# I. Introduction

You will only really need to edit the `config.js` file and the `charadex.css` file. If you would like to edit it further, you will need some knowledge of CSS, HTML, and JS (if you want to get really fancy). I have some more in-depth explanations on these topics in the [v1.5.0 Site Set-Up](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Site-Set-Up) documentation, but I won't be continuing this trend since I am a very bad teacher ✌️

&nbsp;

## Navigation

1. [Introduction](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#i-introduction)
1. [Configuring the Site](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#ii-configuring-the-site)
    - [Boilerplate](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#boilerplate)
    - [Basic Config](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#basic-config)
    - [Sort](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#sort)
    - [Pagination](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#pagination)
    - [Filters](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#filters)
    - [Faux Folders](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#faux-folders)
    - [Search](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#search)
    - [Profile Prev Next Links](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#profile-prev-next-links)
    - [Related Data](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#related-data)
    - [Index](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#index)
1. [Minor Pages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up#iii-minor-pages)

&nbsp;

# II. Configuring the Site

By now, you should've already configured the baseline information that your dex needs to run. If you haven't, please return to the [Getting Started](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Getting-Started) documentation.  

From here I'll be explaining what the basic page configuration options are and what the do. All configs for all site pages are the same, save for the `index` config.

&nbsp;

## Boilerplate

``` JSON

charadex.page.[NAME OF PAGE] = {

  sheetPage: '',
  sitePage: '',
  dexSelector: '',
  profileProperty: '',

  sort: {
    toggle: false,
    sortProperty: '',
    order: '',
    parameters: []
  },

  pagination: {
    toggle: false,
    bottomToggle: false,
    amount: 24,
  },

  filters: {
    toggle: false,
    parameters: {}
  },

  fauxFolder: {
    toggle: false,
    folderProperty: '',
    parameters: [],
  },

  search: {
    toggle: false,
    filterToggle: false,
    parameters: []
  },

  prevNext: {
    toggle: false,
  },

};

```

&nbsp;



## Basic Config

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `sheetPage` | string | This is the name of the page the information is stored. You won't need to change this, as it takes information from `charadex.sheet.pages` config. |
| `sitePage` | string | This is the name of the site page the information is hosted on. For example, the **masterlist** information is hosted in the `masterlist.html` - so the value should be 'masterlist'. |
|`dexSelector` | string | This is a specific word that's used in classes and id's to initialize Charadex. See below for more information. |
|`profileProperty` | string | This is a property from the sheet needed to create links to profiles. For example, the masterlist uses the `design` property. |

#### Extra Info
`dexSelector`
> This is a specific word that's used in classes and id's to initialize Charadex. I've defaulted to `charadex`, so you will see classes and id's in the HTML called `charadex-gallery` and `charadex-gallery-item`. If you change the selector to something different, like `inventory`, you will need to change the selectors in the HTML to. In this case, it would be changing items like `charadex-gallery` to `inventory-gallery`. <br>
> This will need to be done if you plan on having more than 1 list/gallery in a page. If you want a clearer example, you can look at the user profile section in `inventory.html`.

&nbsp;

## Sort

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
|`toggle` | boolean | Whether you want to sort the dex or not. |
|`sortProperty` | string | Which propery you want to sort by. |
|`order` | string | **asc** [1, 2, 3, 4, 5] or **desc** [5, 5, 3, 2, 1] |
|`parameters` | array | Will sort an array by words instead. |

&nbsp;

## Pagination

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
|`toggle` | boolean | Whether you want a pagination or not. |
|`bottomToggle` | boolean | Whether you want the bottom pagination or not. Note that if this toggle is `true`, the bottom pagination must be in the HTML file - else List.js will produce an error. |
|`amount` | number | The amount of items per page. |

&nbsp;

## Filters

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `toggle` | boolean | Whether you want filters or not. |
| `parameters` | object | What property you would like to filter through, followed by words to filter by. |

&nbsp;

## Faux Folders

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `toggle` | boolean | Whether you want fauxFolders or not. |
| `folderProperty` | string | What property you would like to filter through. |
| `parameters` | array | The words to filter by. |

&nbsp;

## Search

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `toggle` | boolean | Whether you want a search or not. |
| `filterToggle` | boolean | If you want to allow users to search by specific properties. |
| `parameters` | array | The properties to filter by. |

&nbsp;

## Profile Prev Next Links

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `toggle` | boolean | Whether you want the prevNext links on profiles or not. |

&nbsp;

## Related Data

Related data is set up similar to an original configuration, it's just nested inside of the original page config in the `relatedData` property. These will related data to the original config through properties. The related data **must** be referenced by its `sheetPage`, and **must** have the following keys.

| Option | Input Type | Description                                                |
|---------:|:---------:|:---------------------------------------------------------- |
| `primaryProperty` | string | The related property from the original config. |
| `relatedProperty` | string | The related property from the related config. |

For example, if were importing masterlist data into user inventories, and we wanted to relate ownership, the `primaryProperty` would be the `username` property from the **Inventory Sheet**, and the `relatedProperty` would be `owner` property from the **Masterlist Sheet**. 

&nbsp;

## Index

The index is custom built but just imports configurations from the related configs. (Seen as `... charadex.page.[config name],`). You can add more but you will need to also need to add to the `index.js` and `index.html` files.

The only important config property is the `amount` property. This is the amount of items that will show on the index page.


&nbsp;

# III. Minor Pages

These are just some extra pages I've set up for you. You're free to delete them if you don't need them (this goes for all pages, tbh).

**Species**
> This page is intended for your personal use as needed. You have the option to delete it and remove the link from the navigation bar as desired.

**World**
> Similar to the template for species information, this page can be customized to suit your needs. Feel free to delete it and remove the corresponding link from the navigation bar as needed.

**Terms**
> Another page for customization to fit your preferences. I've included general terms as a starting point for your convenience, and I encourage you to review and tailor them to meet your specific requirements.

**404**
> This is a basic page that can be customized as a 404 Error page for Github Pages. Feel free to make any necessary edits or adjustments.

&nbsp;

From here you should be all set and good to go! Happy Charadex-ing! 🥂