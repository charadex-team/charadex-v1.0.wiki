# I. Introduction
This will be a cleaner version of the [v1.5.0 Documentation](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Sheet-Set-Up). Nothing has changed about the sheet. If you were using v1.4.0 of the sheet and want to transfer over to v1.5.0, I suggest using the wiki linked, or wait for v1.5.6.

&nbsp;

> [!CAUTION]  
> **DO NOT SAVE ANY PERSONAL DATA SUCH AS EMAILS TO THIS SHEET!!!** This sheet is **PUBLIC**, even **HIDDEN ENTRIES** can be found. I can not stress how much you shouldn't save ANY PERSONAL DATA.

&nbsp;

## Navigation

1. [Introduction](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Sheet-Set-Up#i-introduction)
1. [Manipulating Data](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Sheet-Set-Up#ii-manipulating-data)
1. [Sheet Pages](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Sheet-Set-Up#iii-sheet-pages)

&nbsp;

# II. Manipulating Data

Some familiarity with Google Sheets is required for editing purposes. You can view all Google Sheet Tips & Tricks I have [here](https://github.com/charadex-team/charadex-v1.0/wiki/Google-Sheet-Tips). This list isn't exhaustive, there's a lot more you can do and if you would like me to add anything, let me know in the [discord](https://discord.gg/3ghSjBug6a).

&nbsp;

# III. Sheet Pages

These are all the sheet pages and what they can do. You don't _have_ to keep them the way they are, but if you change or add anything, you will need to update the site as well.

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

If you're all ready to go, it's time to set up your brand new site. Feel free to continue onto the [Site Set-Up](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Site-Set-Up).