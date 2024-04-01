# I. Definitions

&nbsp;

I'm not very good at explaning things, but hopefully this helps!

&nbsp;

- **Sheet/Google Sheet/Database** - The Google Sheet you're using for Charadex.

- **Column** - The y axis in the Google Sheet - but I will also be referring to the header on the column. (i.e. the 'Design Type' column - the column with all the design types in it)
- **Row/Entry** - The x axis in the Google Sheet. All the information in this corresponds to the ID number.
- **ID** - The ID given to each entry (default: CHA0001).
- **Masterlist** - Dependent on context. If you're working on the sheet, it means the 'Public Masterlist' page. If you're working on the site, it means the page with multiple items on it - not just the singular card.
- **HTML File/HTML** - The `index.html` file.

&nbsp;

---

&nbsp;

<p align="center"><b>You DO NOT need any files other than HTML, JS, and CSS.</b><br />Do not yell at me if Neocities says you need premium to upload another file type.</p>

&nbsp;

---

&nbsp;

# II. Quickstart

&nbsp;

I will only be showing how to host on Neocities. You can host anywhere that takes .html, .css, and .js files but I feel like this is the easiest for everyone.

- Copy [this Google Sheet](https://docs.google.com/spreadsheets/d/1l_F95Zhyj5OPQ0zs-54pqacO6bVDiH4rlh16VhPNFUc/copy) to your Google Drive.

- **Share** the entire sheet via link. Make sure it is View Only - do not allow anyone to edit.
- Download [the most current version of Charadex](https://github.com/cheeriko/charadex/releases/latest) and extract the .zip folder.
- Sign Up or Sign In to [Neocities](https://neocities.org/).
- Go to **Edit Site** and delete all files except the `index.html` file.
- Open the unzipped Charadex file and upload the `index.html` file and the style folder to your Neocities. Make sure that `charadex.css` and `charadex.js` are in the `styles` folder.
- Go to the `index.html` file and look for the `yourOptions` portion near the top of the page. Replace the `sheetID` string with a link to your google sheet.
- **Optional:** If you're using an old sheet instead of the new one, fill `sheetPage` in with the word 'masterlist'. If you changed the masterlist's page name on your sheet, fill `sheetPage` in with that page name.
- Your site should be up and running from here.

Now you can finish setting up [your sheet](https://github.com/cheeriko/charadex/wiki/Sheet-Set-Up) or [your site](https://github.com/cheeriko/charadex/wiki/Site-Set-Up). (I recommend sheet first.)

&nbsp;

---