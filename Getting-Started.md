# I. Definitions

&nbsp;

I'm not very good at explaining things, but hopefully this helps!

- **Sheet/Google Sheet/Database** - The Google Sheet you're using for Charadex.
- **Column** - The y axis in the Google Sheet - but I will also be referring to the header on the column. (i.e. the 'Design Type' column - the column with all the design types in it)
- **Row/Entry** - The x axis in the Google Sheet. All the information in this corresponds to the ID number.
- **ID** - The ID given to each entry (default: CHA0001).
- **Masterlist** - Dependent on context. If you're working on the sheet, it means the 'Masterlist' page. If you're working on the site, it means the page with multiple items on it - not just the singular card.

&nbsp;

---

&nbsp;

# II. Initial Set-Up

This is just a run down of what you'll need to do to get everything ready to run. I intended for this to be plug and play, but Neocities decided to scorn me specifically, _so_ we'll need to do some more work. 

**No matter what, you will need a Github account!!** So I implore you to make one now.

- Copy [this Google Sheet](https://docs.google.com/spreadsheets/d/1l_F95Zhyj5OPQ0zs-54pqacO6bVDiH4rlh16VhPNFUc/copy) to your Google Drive.
- **Share** the entire sheet via link. Make sure it is View Only - do not allow anyone to edit.
- Download [the most current version of Charadex](https://github.com/charadex-team/charadex-v1.0/releases/latest) and extract the .zip folder.
- Sign in to [Github](https://github.com/) and [make a new repository](https://github.com/new).
- Name it anything you want, select private for now, create your new repo.
- Select the **uploading an existing file** link.
- Because Github is a weirdo, you will need to highlight all the files in then **unzipped charadex file** and then **drag and drop** them into the upload area. Otherwise, you'll have to import only the first .html files and then have to upload the folders later. After they're uploading, hit **commit changes**, your repo should be ready to go!

&nbsp;

---

&nbsp;

# III. Getting Ready to Host

These are the changes you _need_ to make before you host anywhere.

&nbsp;

### HTML Outside of Folders
- Update `<title>Charadex</title>` with your website name.
- Update `<meta property="url" content="https://www.charadex.com/" />` with your intended site URL.
- Update `<meta name="description" content="A tool for organizing small ARPGs and species.">` with your site's description.
- For all .html with the `yourOptions` section, update `sheetID: "1GwgfLizD3HQCieGia6di-TfU4E3EipT9Jb0BDZQwNak",` with your sheet's ID.

&nbsp;

### `Includes` folder
> The following are optional changes to the header and footer. I'm pointing them out so you don't forget to change or remove some links!

**header.html**
- Update the Toyhou.se link: `<a class="dropdown-item" href="#">Toyhou.se World</a>`
- Update the Discord Server link: `<a class="dropdown-item" href="#">Discord Server</a>`
- Update the Help Desk link: `<a class="dropdown-item" href="">Help Desk</a>`

**footer.html**
- Update all social media links
- Add your credits for the species

&nbsp;

---

&nbsp;

<div align="center">From here, you're ready to go. I suggest looking into where you want to <a href="https://github.com/cheeriko/charadex/wiki/Hosting">host</a><br>before setting up sheets or editing the website any further.</div>

&nbsp;

---