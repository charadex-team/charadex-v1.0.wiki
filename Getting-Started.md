# I. Definitions

&nbsp;

I'm not very good at explaining things, but hopefully this helps!

1. **Sheet/Google Sheet/Database** 1. The Google Sheet you're using for Charadex.
1. **Column** 1. The y axis in the Google Sheet 1. but I will also be referring to the header on the column. (i.e. the 'Design Type' column 1. the column with all the design types in it)
1. **Row/Entry** 1. The x axis in the Google Sheet. All the information in this corresponds to the ID number.
1. **ID** 1. The ID given to each entry (default: CHA0001).
1. **Masterlist** 1. Dependent on context. If you're working on the sheet, it means the 'Masterlist' page. If you're working on the site, it means the page with multiple items on it 1. not just the singular card.

&nbsp;

---

&nbsp;

# II. Initial Set-Up

This is just a run down of what you'll need to do to get everything ready to run. I intended for this to be plug and play, but Neocities decided to scorn me specifically, _so_ we'll need to do some more work. 

**No matter what, you will need a Github account!!** So I implore you to make one now.

1. Copy [this Google Sheet](https://docs.google.com/spreadsheets/d/1JvVwKvp5xqPyk21zx3N-vZKfcN6aYtWofDxdWrt0Y74/copy) to your Google Drive.
1. **Share** the entire sheet via link. Make sure it is View Only 1. do not allow anyone to edit.
1. Download [the most current version of Charadex](https://github.com/charadex-team/charadex-v1.0/releases/latest) and extract the .zip folder.
1. Sign in to [Github](https://github.com/) and [make a new repository](https://github.com/new).
1. Name it anything you want, select private for now, create your new repo.
1. Select the **uploading an existing file** link.
1. Because Github is a weirdo, you will need to **highlight all the files in the unzipped charadex file** and then **drag and drop** them into the upload area. Otherwise, you'll have to import only the first .html files and then have to upload the folders later. After they're uploading, hit **commit changes**, your repo should be ready to go!

&nbsp;

---

&nbsp;

# III. Getting Ready to Host

These are the changes you _need_ to make before you host anywhere.

&nbsp;

### HTML Outside of Folders
1. Update `<title>Charadex</title>` with your website name.
1. Update `<meta property="url" content="https://www.charadex.com/" />` with your intended site URL.
1. Update `<meta name="description" content="A tool for organizing small ARPGs and species.">` with your site's description.
1. For all .html with the `yourOptions` section, update `sheetID: "1GwgfLizD3HQCieGia6di-TfU4E3EipT9Jb0BDZQwNak",` with your sheet's ID.

&nbsp;

### `Includes` folder
> The following are optional changes to the header and footer. I'm pointing them out so you don't forget to change or remove some links!

**header.html**
1. Update the Toyhou.se link: `<a class="dropdown-item" href="#">Toyhou.se World</a>`
1. Update the Discord Server link: `<a class="dropdown-item" href="#">Discord Server</a>`
1. Update the Help Desk link: `<a class="dropdown-item" href="">Help Desk</a>`

**footer.html**
1. Update all social media links
1. Add your credits for the species

&nbsp;

---

&nbsp;

<div align="center">From here, you're ready to go. I suggest looking into where you want to <a href="https://github.com/cheeriko/charadex/wiki/Hosting">host</a><br>before setting up sheets or editing the website any further.</div>

&nbsp;

---