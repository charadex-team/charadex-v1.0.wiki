
# I. Sheet Pages

&nbsp;

## Options

This allows you to change a few things, such as the filler MYO image and the ID prefix, to better fit your species and taste. Notes are added to the sheet for clarity, but you can remove all the text from them to delete them if they're getting in the way.

<details><summary>View options & their explanations</summary>

&nbsp;

- **Prefix for Autonumber** - The default letters that preceeds the ID number. I suggest no more than 4.

- **Number System** - The initial amount of numbers you want shown in the ID.  
  
  0 = CHA1  
  00 = CHA01  
  000 = CHA001  
  and so on and so forth.

- **MYO Placeholder Image** - The default image you want shown if there isn't a design yet.

&nbsp;

The following will be used to fill out the log dropdowns (a QOL feature for logging) and to add species specific prefixes or MYO images.

&nbsp;

- **Design Types** - List of design types. (I use this to separate MYOs, Guests Designs, and Official Designs).

- **Status** - List of trade statuses.
- **Transaction Types** - List of transactions types.
- **Species** - List of species.
- **Prefixes** - List of prefixes for the autonumber that will be used based on the species of the entry. Once you fill this out, the autonumber will stop using the default prefix completely for all entries.
- **MYO Placeholder** - List of MYO images that will be used based on the species of the entry.  
</details>

&nbsp;

## Masterlist Log

This is the list of columns in the Masterlist Log sheet. If a column is optional, that means you can remove it without breaking charadex.

<details><summary>View columns & their explanations</summary>

&nbsp;

- **ID** - [Required] This automatically adds a transaction number to your new entry. Do not edit this at all. If you add your own ID number, it will break the formula.  

  Note: The number will not reset when you add a new entry with a new species. This is a limitation of Google Sheets.

- **Update ID** - [Required] If your updating an old entry, fill this in with said entry's ID.
- **Image** - [Optional] The image for said entry. This column has a special formula - only delete this column if your dead set on never using images. 

  If you don't want to use it but don't want to delete it, highlight the entire image column, right click, and select 'hide column'.

- **Species** - [Optional] The dropdown will fill with the list of species you made in `Options`. If you've also filled out the prefixes list, it will change the number prefix to the one you assigned for the species.
- **Owner** - [Optional] Owner of design at time of logging.
- **Artist** - [Optional] Artist of image at time of logging.
- **Designer** - [Optional] Designer of design at time of logging.
- **Worth** - [Optional] Worth of design at time of logging.
- **Status** - [Optional] Trade status of design at time of logging. The dropdown will fill with the list of statuses you made in `Options`.
- **Design Type** - [Optional] Type of design. The dropdown will fill with the list of design types you made in `Options`.
- **Transaction Type** - [Optional] Type of design. The dropdown will fill with the list of design types you made in `Options`.
- **Notes** - [Optional] Any extra notes about the design. These will be overwritten if you update them via a new line so stay frosty!
- **Proof** - [Optional] Proof of transaction.  
</details>

&nbsp;

## Public Masterlist

This is the final conglomerate of the logs, and the sheet you'll be pulling information from.

You'll only need to edit this sheet if you're adding extra columns.

&nbsp;

## Warnings

- Original log entries should not be deleted - it will shift the ID numbers.
- I do not recommend logging URLs anywhere other than the **Image** column.
- Adding more images will require knowledge of JS and List.js to show them on site!

&nbsp;

---

&nbsp;

# II. Manipulating Data

&nbsp;

```
Important: These images below are OLD - one day I will rerecord them...one day.
```

&nbsp;

## Adding an Entry

<details><summary>:framed_picture: Example Image</summary>

![image](https://raw.githubusercontent.com/cheeriko/charadex/master/assets/wiki/newentry.gif)

</details>

1. Right click on Row 2 and then click Insert 1 Above.
1. Add information. If it's a new entry, leave Updated ID blank. If you're updating, make sure to write out the ID.
1. You're done! But make sure to check the bank once you're done in case something doesn't look right.

&nbsp;

## Changing Usernames

<details><summary>:framed_picture: Example Image</summary>

![image](https://raw.githubusercontent.com/cheeriko/charadex/master/assets/wiki/replacename.gif)

</details>

1. In the log, press `CTRL + F` and then type in the old username.
1. Press the button with 3 dots and enter the Replace with portion with the new username.
1. Press **Replace all** and you're done!

&nbsp;

## Adding Traits (to the Sheet Only)

<details><summary>:framed_picture: Example Image</summary>

![image](https://raw.githubusercontent.com/cheeriko/charadex/master/assets/wiki/newtrait1.gif)

</details>

1. Make the trait row in the Masterlist Log table, I recommend putting it before **Notes**.

<details><summary>:framed_picture: Example Image</summary>

![image](https://raw.githubusercontent.com/cheeriko/charadex/master/assets/wiki/newtrait2.gif)

</details>

2. Make the same rows in the Masterlist table.
1. Click any of the headers that are **not** ID or Image. Press `ctrl + c` to copy.
1. Click on any of the new column header and press `ctrl + v`. This will paste the formula and automatically change the referenced cells so you don't have to change anything in the formula.

&nbsp;

If you want to show new or renamed columns on the site, you'll need to edit the HTML as well. Please head [here](https://github.com/cheeriko/charadex/wiki/Site-Set-Up#ii-adding-new-information) for more information.

&nbsp;

---