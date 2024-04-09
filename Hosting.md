# I. Choosing a Host

I'll only be explaining how to host on [Github](https://github.com/) and [Netlify](https://www.netlify.com/) for now.

**Neocities is no longer a viable free option for anyone who made an account after mid-2023.** They've updated their CORS policy to block any 3rd party sites from being imported, so you can no longer import via google sheets.

> [!IMPORTANT]
> And remember, **you will need a Github repository**! If you haven't created one, please go back to the [Getting Started](https://github.com/cheeriko/charadex/wiki/Getting-Started) page and follow those steps.

&nbsp;

---

&nbsp;

# II. Github

You can host on Github for free, but your repository **must be public**! If you'd like it to be private, it'll be about $4 a month.

Also keep in mind that Github's changes to your site are not instaneous - it takes a bit for it update the site.

**To host:**
1. Go to you repository's `Settings`.

1. <details><summary>:framed_picture: If you plan on hosting for free, scroll all the way down the page to <b>Danger Zone</b></summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/a5643195bb1a2a06291ccf9caba4eea2413dfea4/wiki_assets/hosting/githost_tut_01.png"></details>

1. Select **Change Visibility** and **Change to Public** - follow the steps given.

1. <details><summary>:framed_picture: After that, in the right-hand sidebar, select <b>Pages</b></summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/a5643195bb1a2a06291ccf9caba4eea2413dfea4/wiki_assets/hosting/githost_tut_02.png"></details>

1. In the options, select the **Main** and **/(root)** branch to deploy from.
1. Hit save, your site will take a moment to deploy.
1. In the **Code** menu, your repo's homepage, there will be a yellow dot loading under **Deployments** - once it turns green, your site will be up and ready.
1. Once it's ready, you can click the link to the deployment and find the link to your website under 'Latest Deployments'.

You should be good to go from there!

&nbsp;

---

&nbsp;

# III. Netlify

This tutorial will be based off of [Avistella's forum post on Toyhou.se](https://toyhou.se/~forums/14421.help-questions/483533.netlify-charadex-tutorial-solved?page=0#post-7480675). Huge thanks to them for helping others out with hosting while I was away <3 

First, you'll need a [Netlify account](https://app.netlify.com/). Skip the getting to know you screen and deployment screen.

1. <details><summary>:framed_picture: Find the <b>Sites</b> page and select <b>Add New Site</b> then <b>Import Existing Project</b></summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/6a0ca3f28c890cfbf5bee3d82b735e7592d08d12/wiki_assets/hosting/netlify_tut_01.png"></details>

1. <details><summary>:framed_picture: Select <b>Deploy with Github</b> and authorize Netlify</summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/f1fc926720ede9fbba46ce00e6ac3706a2fdbbb9/wiki_assets/hosting/netlify_tut_02.png"></details>

1. Select your account to install
1. Select **Only Select Repositories** and choose your site
1. Select that repository after the window closes out

1. <details><summary>:framed_picture: Fill out the configuration with your <b>Site Name</b> and make sure it deploys from the <b>Main</b> branch, click <b>Deploy</b></summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/f1fc926720ede9fbba46ce00e6ac3706a2fdbbb9/wiki_assets/hosting/netlify_tut_03.png"></details>

1. From there it will take a moment to deploy

1. <details><summary>:framed_picture: Go to the <b>Deploys</b> menu to get the link to your site</summary><img src="https://github.com/charadex-team/charadex-v1.0/blob/f1fc926720ede9fbba46ce00e6ac3706a2fdbbb9/wiki_assets/hosting/netlify_tut_04.png"></details>

&nbsp;

---

&nbsp;

# IV. Other viable options

- [Neocities](https://neocities.org/) is still viable if you pay for the pro version. It's much faster to update and edit from there as it's made to be user friendly.
- [Nekoweb](https://nekoweb.org/) is similar to Neocities and promises a non-strict CORS Policy for free.
- [DigitalOcean](https://www.digitalocean.com/) apparently has a free tier? But I'm not familiar at hosting on it.
- [AWS](https://aws.amazon.com/) has a free tier but again, I'm not familiar at hosting on it.

If you know of any other sites, particularly user friendly ones, please let me know in the [discord server](https://discord.gg/3ghSjBug6a)!

&nbsp;

---