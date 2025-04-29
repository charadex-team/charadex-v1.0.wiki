# I. Initial Set-Up

1. If you haven't already, **create a GitHub account**. You'll need this to save and host your code.  
1. Download or pull the [Charadex-v1.5.5-develop](https://github.com/charadex-team/charadex-v1.0/tree/v1.5.5-develop) branch. ([Direct download link.](https://github.com/charadex-team/charadex-v1.0/archive/refs/heads/v1.5.5-develop.zip))  
1. Copy the [v1.5.0 Google Sheet](https://docs.google.com/spreadsheets/d/1GwgfLizD3HQCieGia6di-TfU4E3EipT9Jb0BDZQwNak/). ([Direct download link.](https://docs.google.com/spreadsheets/d/1GwgfLizD3HQCieGia6di-TfU4E3EipT9Jb0BDZQwNak/copy))  
1. **Share** the entire sheet via link. Make sure it is **View Only** — do not allow anyone to edit.  
1. Sign in to GitHub and [create a new repository](https://github.com/new).  
1. Name it anything you want, select private repository for now, and create your new repo.  
1. Select the **upload an existing file** link and upload all the files in the unzipped folder.
1. After they're uploaded, hit **commit changes**, and your repo should be ready to go!

&nbsp;

> [!NOTE]  
> When you upload the files, you will need to **highlight all the files in the unzipped Charadex folder** and then **drag and drop** them into the upload area. <br><br>
> Otherwise, you'll need to upload one file and then upload the other files and folders later.  

&nbsp;

# II. Getting Ready to Host

These are the changes you should to make before you host anywhere.

&nbsp;

## Update Site Metadata

You only need to really make these changes on the index.html file - but if you want your site links and indexing to look right, you should do it on every page.

1. Update `<title>Charadex</title>` with your website name.
1. Update `<meta name="url" content="https://www.charadex.com/" />` with your intended site URL.
1. Update `<meta name="description" content="A tool for organizing small ARPGs and species.">` with your site's description.

&nbsp;

## Change the Site Config

Find the config.js file in `styles/js/config.js` and update the following:

**Site**
- `title`: Your site title
- `online`: Your site URL
- `local`: Your site description

**Sheet**
- `id`: Your sheet ID
- `pages`: If you have any pages named differently, I suggest you update this if any of your sheets are named differently.
- `options`: Fill this with the options from your sheet. I've opted for this method so you have more control over what's on the site.

&nbsp;

## Images

Find the assets folder to update the following:

- `meta.png`: Image that shows up in embedded links to your site 
- `favicon.png`: The little icon next to your site name in browser tabs

&nbsp;

## Other Files
Check these files and update any important links and information.
- `index.html`
- `tos.html`
- `includes/header.html`
- `includes/footer.html`

&nbsp;

From here, you're ready to go. I suggest looking into where you want to <a href="https://github.com/charadex-team/charadex-v1.0/wiki/Hosting">host</a> before setting up sheets or editing the website any further.

If you have already found your host, continue to the [Sheet Set-Up Guide](https://github.com/charadex-team/charadex-v1.0/wiki/v1.5.5-Sheet-Set-Up).