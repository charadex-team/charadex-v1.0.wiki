# Introduction
The spreadsheet has undergone significant expansion with the introduction of version 1.5, resulting in increased complexity. While some features have been removed, many new ones have been added to enhance the logging process and improve overall efficiency and organization.

&nbsp;

1. [Features](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#i-features)
1. [Manipulating Data](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#ii-manipulating-data)
   - [Important Shortcuts](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#important-shortcuts)
   - [Changing Usernames](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#changing-usernames)
   - [Adding New Rows](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#adding-new-rows)
   - [Adding New Columns](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#adding-new-columns)
1. [Sheet Pages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#iii-sheet-pages)
   - [Options](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#options)
   - [Masterlist](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#masterlist)
   - [Inventory](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#inventory)
   - [Items](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#items)
   - [Traits](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#traits)
   - [Prompts](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#prompts)
   - [FAQ](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#faq)
   - [Mods](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#mods)
1. [Advanced Usages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#iv-advanced-usages)
   - [Creating New Dropdowns](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#creating-new-dropdowns)
1. [Transfering from v1.4 to v1.5](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.0-Sheet-Set-Up#v-transfering-from-v14-to-v15)

&nbsp;

# I. Features

These are features I've added in to make our lives easier.

&nbsp;

**Automatic IDs**
   > The Masterlist, Inventory, Items, Traits, Prompts, and FAQ sheets are equipped with an automatic identification system that prevents the JavaScript from displaying duplicate entries. It is important not to alter these IDs.
   > 
   > The Masterlist has two different IDs - `ID` and `Sub ID`. The **Sub ID** is mainly for the visual purposes and the **ID** is a fallback in case the **Sub ID** is changed.
   >
   > The **Sub ID** will be assigned based on species prefixes, with each species being designated a unique number. So instead of `CAT0001, DOG0002, BUN0003, CAT0004, CAT0005, BUN0006` it will be `CAT0001, DOG0001, BUN0001, CAT0002, CAT0003, BUN0002`. (Hopefully this eliminates the need for multiple masterlists!)

**Option to Hide Information**
   > A new feature has been added to each sheet that allows users to hide items from view on the site. It is important to note that this action does not completely obscure the information from the public, as individuals with a link to the sheet can still access the information.

**Autofill Dropdowns**
   > There are now several dropdown menus available to assist in expediting the completion of information. All default dropdown options can be modified through the `Options` sheet.

**Highlighting Duplicate Entries in Inventory**
   > If you notice a name highlighted in red on the `Inventory` Sheet, it indicates a duplicate entry and that the user already possesses a bank account.

&nbsp;

&nbsp;

# II. Manipulating Data

Some familiarity with Google Sheets is required for editing purposes. While the following list is not comprehensive, it covers the basic knowledge necessary to effectively utilize Charadex. I encourage you to search for any additional information or questions you may have regarding Google Sheets and its functionalities.

&nbsp;

## Important Shortcuts

**Paste Plain Text**
   > Use `CTRL` + `Shift` + `V` to post information in a cell with no formatting.

**Create New Line**
   > To insert a new line in a cell, type in the cell as usual and then use the keyboard shortcut `Alt` + `Enter`.

**Current Date**
   > To display the current date, simply click inside the cell and then press `Ctrl` + `:` on the keyboard.

**Resize Row or Column**
   > To adjust the row or column size, right-click on the row number or column letter and choose the option `Resize Row/Column`.

**Find Info**
   > To locate information in the sheet, please use the keyboard shortcut `Ctrl` + `F`.
   >
   > Selecting the **3 dots** button in the menu will enable you to access the _Find and Replace_ function to update information.

**HTML**
   > As a tip, you can utilize basic HTML in cells, which will display properly on the site.

&nbsp;

## Changing Usernames

   1. In the sheet, press `CTRL` + `F` and select the button with **3 Dots** - a **Find and Replace** menu should pop up.
   1. Fill in the first option with the old username and the second option with the new username.
   1. Press `Replace All`.

&nbsp;

## Adding New Rows

> To keep the cell's dropdowns, checkboxes, and other data validations, I implore you to use the followin method instead of select the 'Add [x] more rows...' button at the bottom of the page.

   1. Click on the first row, then press the `Shift` key and click on the row before the last row.
   1. Right click and select the `+ Insert [x] Rows Below` option.
   1. You should have extra rows with the data validated cells intact.

&nbsp;

## Adding New Columns

   1. Right click a column and select either `+ Insert 1 Column Left` or `+ Insert 1 Column Right`.
   1. You have the option to utilize the same method as the rows mentioned previously.

&nbsp;

&nbsp;

# III. Sheet Pages

All the pages of the document along with their corresponding features are listed with detailed explanations. Please note that these options may be utilized in various ways beyond their intended purpose.

&nbsp;

## Options

> [!WARNING]
> Please refrain from rearranging any of the options as it may cause the sheet to malfunction, especially in the Species section.

| Option | Description                                                |
| --------- | ---------------------------------------------------------- |
| **Prefix for Sub ID** | The global Sub ID prefix - species specific can be changed under the `Prefixes` option |
| **Number System** | How you'd like the Sub ID's to be numbered |
| **MYO Placeholder** | The global MYO image for easy copy/pasting |
| **Design Types** | What type of designs you'll be hosting |
| **Statuses** | The statuses of design |
| **Rarity** | Rarities for all things - designs, traits, items, etc. |
| **Species** | List of species |
| **Prefixes** | The species prefixes - make sure they're in line with the correct species from the `Species` option as these are what's used to automatically fill the `Prefix` section of the `Masterlist` sheet |
| **MYO Placeholder** | The species MYO images - for easy copy/paste |
| **Item Types** | Types of items - used for categorizing them in user inventories |
| **Trait Types** | Types of traits |
| **Etc...** | I've left empty spaces in case you'd like to create your own dropdowns |

&nbsp;

## Masterlist

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Prefix** | :heavy_check_mark: | Automatically Filled |  Prefix for species |
| **Sub ID** | :heavy_check_mark: | Automatically Filled | A secondary ID for aesthetic purposes |
| **Image URL** | :x: | URL | It's looking for a Google Drive image link - though you can use any link |
| **Image** | :x: | Automatically Filled | This will change any Google Drive links into [img-l.ink](https://img-l.ink/) links so they'll show up properly on the site - otherwise it'll use the link from Image URL instead |
| **Preview** | :heavy_check_mark: | Automatically Filled | Shows you a preview of the image - only to make editing easer |
| **Species** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Design Type** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Owner** | :heavy_check_mark: | Username | Self explanatory |
| **Artist** | :heavy_check_mark: | Username | Self explanatory |
| **Designer** | :heavy_check_mark: | Username | Self explanatory |
| **Value** | :heavy_check_mark: | Number | How much the design is worth |
| **Status** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Rarity** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Traits** | :heavy_check_mark: | Text | List of traits, you can use `Alt` + `Enter` to make a new line |
| **Notes** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

&nbsp;

## Inventory

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Username** | :x: | Username | Self explanatory | 
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Item...** | :heavy_minus_sign: | Number | You will have to add more items to the first row. Make sure they're titled the same as the items in the `Items` sheet - or else they won't show up properly on the site. |

&nbsp;

## Masterlist & Inventory Logs

> [!IMPORTANT]
> These are completely optional to use but I felt it would be a good addition for keeping up with transactions.
> If you don't plan on using them, you can safely delete the sheets and remove the 'Transaction Log' sections from the HTML.

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID/Username** | :x: | Text | For the masterlist, if you wish to use the Design ID instead, you can change the title of **ID** column to **Design** and change this line in the JS file `getLog(logArray, singleCard);` to `getLog(logArray, singleCard, "design");` | 
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Timestamp** | :heavy_check_mark: | Date | Double click cell to select date or use CTRL + : to insert date |
| **Mod Username** | :heavy_check_mark: | Dropdown | Will create a dropdown of names based on your staff list - but you can add any username |
| **Reason** | :heavy_check_mark: | Text | Reason for log |

&nbsp;

## Items

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID |
| **Item** | :x: | Text | Name of the item |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Image URL** | :x: | URL | It's looking for a Google Drive image link - though you can use any link |
| **Image** | :x: | Automatically Filled | This will change any Google Drive links into [img-l.ink](https://img-l.ink/) links so they'll show up properly on the site - otherwise it'll use the link from Image URL instead |
| **Preview** | :heavy_check_mark: | Automatically Filled | Shows you a preview of the image - only to make editing easer |
| **Type** | :x: | Dropdown | Self explanatory |
| **Rarity** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Price** | :heavy_check_mark: | Number | How much item costs |
| **Description** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

&nbsp;

## Traits

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID |
| **Trait** | :x: | Text | Name of trait |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Image URL** | :x: | URL | It's looking for a Google Drive image link - though you can use any link |
| **Image** | :x: | Automatically Filled | This will change any Google Drive links into [img-l.ink](https://img-l.ink/) links so they'll show up properly on the site - otherwise it'll use the link from Image URL instead |
| **Preview** | :heavy_check_mark: | Automatically Filled | Shows you a preview of the image - only to make editing easer |
| **Type** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Rarity** | :heavy_check_mark: | Dropdown | Self explanatory |
| **Price** | :heavy_check_mark: | Number | How much trait costs |
| **Description** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

&nbsp;

## Prompts

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID |
| **Title** | :x: | Text | Title of prompt or event |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Image URL** | :x: | URL | It's looking for a Google Drive image link - though you can use any link |
| **Image** | :x: | Automatically Filled | This will change any Google Drive links into [img-l.ink](https://img-l.ink/) links so they'll show up properly on the site - otherwise it'll use the link from Image URL instead |
| **Preview** | :heavy_check_mark: | Automatically Filled | Shows you a preview of the image - only to make editing easer |
| **Link** | :x: | URL | Link to turn in the prompt entry |
| **Start Date** | :heavy_check_mark: | Date | Starting date |
| **End Date** | :x: | Date | Ending date - the will be sorted by this date |
| **Description** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

&nbsp;

## FAQ

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **ID** | :x: | Automatically Filled | Row ID |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Question** | :x: | Text | Someone's question, you can use `Alt` + `Enter` to make a new line |
| **Answer** | :x: | Text | Your answer, you can use `Alt` + `Enter` to make a new line |
| **Tags** | :x: | Text | Should be seperated by a comma - this is what the search will filter through on site |

&nbsp;

## Mods

| Column | Removable | Type | Description                                                |
| ---------: | :-----: | ----- | ---------------------------------------------------------- |
| **Username** | :x: | Text | Username of mod |
| **Hide** | :x: | Checkbox | Option to hide from website display |
| **Avatar** | :x: | URL | It's looking for a Google Drive image link - though you can use any link |
| **Image** | :x: | Automatically Filled | This will change any Google Drive links into [img-l.ink](https://img-l.ink/) links so they'll show up properly on the site - otherwise it'll use the link from Image URL instead |
| **Link** | :x: | URL | Link to your mod's Toyhou.se or other social media |
| **Job Title** | :heavy_check_mark: | Text | What their job is in the group |
| **Information** | :heavy_check_mark: | Text | Any notes, you can use `Alt` + `Enter` to make a new line |

&nbsp;

&nbsp;

# IV. Advanced Usages

I will add more information in the future.

&nbsp;

## Creating New Dropdowns

   1. Select the column letter you want to add the dropdown to.
   1. Deselect the first cell by pressing `CTRL` and clicking it.
   1. Right click the highlighted column portion and select `Dropdown`.
   1. Under **Critera** select `Dropdown (from a range)`.
   1. Click the grid icon in the box below.
   1. Select the `Options` sheet and click the first option of the section you'd like to add as a dropdown.
   1. `Shift` + click the last item of that section to highlight the entire thing.
   1. In the `Select a data range` menu, select `OK`.
   1. In the sheet you were editing, there should now be dropdowns that are automatically filled with your selected options.
   1. You can change how they look in the `Advanced Options` menu.

&nbsp;

&nbsp;

# V. Transfering from v1.4 to v1.5

This will be a really simple copy and paste from one sheet to another, literally nothing fancy. 

Note that there will be changes to ID's and old links will most likely not work. If you'd like to use the old way of numbering, please copy paste the following into the **Design** header cell:

```
={"Design"; ARRAYFORMULA(IF(OFFSET(C1:C,1,0)="",,OFFSET(C1:C,1,0) & TEXT(OFFSET(A1:A,1,0),IF(ISBLANK(Options!F5),"0000",Options!F5))))}
```

For this process, we will reference the **Public Masterlist** instead of the log.

1. Remove all prefixes from the `Options` sheet, we want just plain numbers
1. Go to the `Public Masterlist` sheet and in the very first `ID` cell, replace it with this formula `={'Masterlist Log'!A1;SORT(FILTER(OFFSET('Masterlist Log'!A:A,1,0),OFFSET('Masterlist Log'!$A:$A,1,0) <> ""),1,true)}` - this should sort your Public Masterlist by descending order.
1. Copy the relevant columns and paste them into the columns of Charadex v1.5. **Avoid copying and pasting IDs** as they will update automatically. 

I recommend using `ctrl` + `shift` + `v` when pasting to ensure that the content is pasted as plain text and does not overwrite any dropdowns. I also suggest filling out any pertinent information on the log by hand.

Once you're done, you can press `CTRL` + `Z` to undo any changes to your old sheet.